<template>
  <div class="map-container">
    <LMap
      ref="mapRef"
      :zoom="zoom"
      :center="center"
      :bounds="bounds"
      :use-global-leaflet="false"
      @click="handleMapClick"
      class="h-full w-full"
    >
      <LTileLayer
        url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
        attribution='&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
      />
      <LMarker
        v-for="marker in convertedMarkers"
        :key="marker.id"
        :lat-lng="[marker.lat, marker.lon]"
        @click="() => handleMarkerClick(marker)"
      >
        <LIcon
          :icon-size="getMarkerIconSize(marker.id)"
          :icon-anchor="getMarkerIconAnchor(marker.id)"
          :popup-anchor="[0, -10]"
          class-name=""
        >
          <div
            :style="
              getStatusDotStyle(marker.status, isMarkerSelected(marker.id))
            "
          />
        </LIcon>
      </LMarker>
      <LMarker
        v-if="selectionMarker"
        :lat-lng="[selectionMarker.lat, selectionMarker.lon]"
      >
        <LIcon :icon-size="[18, 18]" :icon-anchor="[9, 9]" class-name="">
          <div
            style="
              width: 18px;
              height: 18px;
              border-radius: 50%;
              background: #ef4444;
              border: 3px solid #ffffff;
              box-shadow: 0 1px 6px rgba(0, 0, 0, 0.5);
              box-sizing: border-box;
            "
          />
        </LIcon>
      </LMarker>
    </LMap>
  </div>
</template>

<script setup lang="ts">
import "leaflet/dist/leaflet.css";
import {
  LMap,
  LTileLayer,
  LMarker,
  LIcon,
  LControlLayers,
  LControl,
} from "@vue-leaflet/vue-leaflet";
import { ref, onMounted, watch, computed } from "vue";
import type { LatLngExpression, LeafletMouseEvent } from "leaflet";
import { convertCoordinatesByCountry } from "~/utils/coordinateConverter";

interface Marker {
  id: string;
  lat: number;
  lon: number;
  country: string;
  name: string;
  status?: number | null;
}

const STATUS_COLORS: Record<number, string> = {
  0: "#22c55e", // normal → green
  1: "#eab308", // seasonal → yellow
  2: "#eab308", // internal → yellow
  3: "#ef4444", // discarded → red
};

const props = defineProps<{
  markers?: Marker[];
  enableSelection?: boolean;
  selected?: { lat: number; lon: number } | null;
  selectedMarkerId?: string | null;
}>();

const emit = defineEmits<{
  select: [{ lat: number; lon: number }];
  markerSelect: [Marker];
}>();

const zoom = ref(13);
const mapRef = ref();
const internalSelectedMarkerId = ref<string | null>(null);

const activeSelectedMarkerId = computed(() =>
  props.selectedMarkerId !== undefined
    ? props.selectedMarkerId
    : internalSelectedMarkerId.value,
);

const isMarkerSelected = (id: string) => activeSelectedMarkerId.value === id;

const getMarkerIconSize = (id: string): [number, number] => {
  const size = isMarkerSelected(id) ? 20 : 14;
  return [size, size];
};

const getMarkerIconAnchor = (id: string): [number, number] => {
  const half = isMarkerSelected(id) ? 10 : 7;
  return [half, half];
};

const getStatusDotStyle = (status?: number | null, isSelected = false) => {
  const color =
    status != null && status in STATUS_COLORS
      ? STATUS_COLORS[status]
      : "#808080";
  const size = isSelected ? 20 : 14;
  const border = isSelected
    ? "3px solid #ffffff"
    : "2px solid rgba(255,255,255,0.8)";
  return {
    width: `${size}px`,
    height: `${size}px`,
    borderRadius: "50%",
    background: color,
    border,
    boxShadow: "0 1px 4px rgba(0,0,0,0.4)",
    boxSizing: "border-box" as const,
  };
};

// Default center (London)
const center = ref<[number, number]>([51.505, -0.09]);

// Calculate bounds to fit all markers
// When there's a selection, don't use bounds so center takes over
const bounds = computed<[[number, number], [number, number]] | undefined>(
  () => {
    if (selectionMarker.value) return undefined;
    if (convertedMarkers.value.length === 0) return undefined;

    const lats = convertedMarkers.value.map((m) => m.lat);
    const lons = convertedMarkers.value.map((m) => m.lon);

    return [
      [Math.min(...lats), Math.min(...lons)],
      [Math.max(...lats), Math.max(...lons)],
    ] as [[number, number], [number, number]];
  },
);

// Convert coordinates if in China
const convertedMarkers = computed(() => {
  if (!props.markers) return [];
  return props.markers.map((marker) => {
    const [lat, lon] = convertCoordinatesByCountry(
      marker.lat,
      marker.lon,
      marker.country,
    );
    return { ...marker, lat, lon };
  });
});

const selectionMarker = computed(() => {
  if (!props.enableSelection || !props.selected) return null;
  const [lat, lon] = convertCoordinatesByCountry(
    props.selected.lat,
    props.selected.lon,
    "WGS84",
  );
  return { lat, lon };
});

const handleMapClick = (event: LeafletMouseEvent) => {
  if (props.enableSelection) {
    emit("select", { lat: event.latlng.lat, lon: event.latlng.lng });
  }
};

const handleMarkerClick = (marker: Marker) => {
  internalSelectedMarkerId.value = marker.id;
  emit("markerSelect", marker);
};

// Update center when selection changes
watch(selectionMarker, (newSelection) => {
  if (newSelection) {
    center.value = [newSelection.lat, newSelection.lon];
  }
});

watch(
  () => props.markers,
  () => {
    if (mapRef.value && bounds.value) {
      mapRef.value.leafletObject.fitBounds(bounds.value);
    }
  },
  { immediate: true },
);
</script>

<style scoped>
.map-container {
  height: 100%;
  width: 100%;
}

.map-container :global(.leaflet-container) {
  height: 100%;
  width: 100%;
}
</style>

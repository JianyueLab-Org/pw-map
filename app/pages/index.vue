<script setup lang="ts">
type Post = {
  id: string | number;
  type?: string | null;
  name: string;
  address: string | null;
  description: string;
  user: string | null;
  pickupTime: string | null;
  station: string | null;
  stamp: string | null;
  zipcode: number | null;
  status: number | null;
  format: number | null;
  pictures?: string[] | null;
  lastConfirmedAt?: string | Date | null;
  createdAt: string | Date;
  lat: number;
  lon: number;
};

type DescriptionSegment =
  | { type: "text"; content: string }
  | { type: "link"; label: string; href: string };

const parseDescriptionSegments = (text: string): DescriptionSegment[] => {
  const segments: DescriptionSegment[] = [];
  const regex = /\[([^\]]+)\]\((https?:\/\/[^\s)]+)\)/g;
  let lastIndex = 0;

  for (const match of text.matchAll(regex)) {
    const index = match.index ?? 0;
    if (index > lastIndex) {
      segments.push({ type: "text", content: text.slice(lastIndex, index) });
    }
    segments.push({
      type: "link",
      label: match[1] ?? "",
      href: match[2] ?? "",
    });
    lastIndex = index + match[0].length;
  }

  if (lastIndex < text.length) {
    segments.push({ type: "text", content: text.slice(lastIndex) });
  }

  return segments;
};

const {
  data: posts,
  pending,
  error,
} = await useFetch<Post[]>("/api/posts", {
  server: false,
  lazy: true,
  timeout: 5000,
  retry: 0,
  default: () => [],
});

const { t, locale, locales } = useI18n();
const localePath = useLocalePath();
const switchLocalePath = useSwitchLocalePath();
const supportedLocales = ["en", "zh"] as const;
type SupportedLocale = (typeof supportedLocales)[number];

const localeOptions = computed(() =>
  (locales.value ?? []).map((entry) =>
    typeof entry === "string" ? { code: entry, name: entry } : entry,
  ),
);

const handleLocaleChange = (value: string) => {
  if (!supportedLocales.includes(value as SupportedLocale)) return;
  const path = switchLocalePath(value as SupportedLocale);
  if (path) navigateTo(path);
};

const handleLocaleChangeEvent = (event: Event) => {
  const target = event.target as HTMLSelectElement | null;
  if (!target) return;
  handleLocaleChange(target.value);
};

const normalizeType = (value: unknown) =>
  value === "kiosk" ? "kiosk" : "mailbox";

const showMailbox = ref(true);
const showKiosk = ref(true);

const filteredPosts = computed(() => {
  if (!posts.value) return [];
  return posts.value.filter((post) => {
    if (!Number.isFinite(post.lat) || !Number.isFinite(post.lon)) return false;
    const type = normalizeType(post.type);
    if (type === "mailbox" && !showMailbox.value) return false;
    if (type === "kiosk" && !showKiosk.value) return false;
    return true;
  });
});

const markers = computed(() => {
  return filteredPosts.value.map((post) => {
    return {
      id: String(post.id),
      name: post.name,
      lat: post.lat,
      lon: post.lon,
      country: "cmn",
      address: post.address,
      description: post.description,
      user: post.user,
      pickupTime: post.pickupTime,
      station: post.station,
      stamp: post.stamp,
      zipcode: post.zipcode,
      status: post.status,
      format: post.format,
      type: normalizeType(post.type),
      pictures: post.pictures ?? [],
      lastConfirmedAt: post.lastConfirmedAt ?? null,
      createdAt: post.createdAt,
    };
  });
});

const selectedPostId = ref<string | null>(null);

const selectedPost = computed(() => {
  if (!posts.value || !selectedPostId.value) return null;
  return (
    posts.value.find((post) => String(post.id) === selectedPostId.value) ?? null
  );
});

const selectedIsKiosk = computed(
  () => normalizeType(selectedPost.value?.type) === "kiosk",
);

const selectedDescriptionSegments = computed(() =>
  selectedPost.value
    ? parseDescriptionSegments(selectedPost.value.description)
    : [],
);
  
const handleMarkerSelect = (marker: { id: string }) => {
  selectedPostId.value = marker.id;
};

const clearSelection = () => {
  selectedPostId.value = null;
};

const formatDateTime = (value: string | Date | null | undefined) => {
  if (!value) return "";
  const date = typeof value === "string" ? new Date(value) : value;
  if (Number.isNaN(date.getTime())) return "";
  return new Intl.DateTimeFormat(locale.value || "en-US", {
    dateStyle: "medium",
    timeStyle: "short",
  }).format(date);
};

const formatOptional = (value: unknown) => {
  if (value === null || value === undefined) return "";
  const trimmed = String(value).trim();
  return trimmed === "" ? "" : trimmed;
};

const typeLabel = (value: unknown) =>
  value === "kiosk" ? t("types.kiosk") : t("types.mailbox");

const statusLabel = (value: unknown) => {
  const numeric = Number(value);
  if (!Number.isFinite(numeric)) return "";
  const labels = [
    t("status.normal"),
    t("status.seasonal"),
    t("status.internal"),
    t("status.discarded"),
    t("status.unknown"),
  ];
  return labels[numeric] ?? "";
};

const formatLabel = (value: unknown) => {
  const numeric = Number(value);
  if (!Number.isFinite(numeric)) return "";
  const labels = [
    t("format.wallMountedCube"),
    t("format.freestandingCylinder"),
    t("format.freestandingRectangularPrism"),
    t("format.noPhoto"),
  ];
  return labels[numeric] ?? "";
};

watch(
  markers,
  (next) => {
    if (!selectedPostId.value) return;
    const stillVisible = next.some(
      (marker) => marker.id === selectedPostId.value,
    );
    if (!stillVisible) selectedPostId.value = null;
  },
  { immediate: true },
);
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-slate-100">
    <div class="flex flex-col gap-6 px-6 py-7">
      <header class="flex flex-wrap items-center justify-between gap-4">
        <div>
          <p
            class="text-xs font-semibold uppercase tracking-[0.2em] text-red-300"
          >
            {{ $t("app.tagline") }}
          </p>
          <h1 class="mt-2 text-2xl font-semibold text-slate-50">
            {{ $t("app.title") }}
          </h1>
          <p class="mt-1 text-sm text-slate-300 hidden sm:block">
            {{ $t("app.subtitle") }}
          </p>
        </div>
        <div class="flex items-center gap-3">
          <label class="sr-only" for="locale-switcher">
            {{ $t("ui.language") }}
          </label>
          <select
            id="locale-switcher"
            :value="locale"
            class="rounded-full border border-slate-700 bg-slate-900/70 px-3 py-2 text-xs font-semibold text-slate-100 transition hover:border-red-400 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500/30"
            @change="handleLocaleChangeEvent"
          >
            <option
              v-for="option in localeOptions"
              :key="option.code"
              :value="option.code"
            >
              {{ option.name ?? option.code }}
            </option>
          </select>
          <NuxtLink
            :to="localePath('/new-post')"
            class="rounded-full bg-red-500 px-5 py-2.5 text-sm font-semibold text-white shadow-lg shadow-red-500/20 transition hover:-translate-y-0.5 hover:bg-red-400"
          >
            {{ $t("actions.newPost") }}
          </NuxtLink>
        </div>
      </header>

      <div class="flex flex-wrap items-center gap-3 text-xs text-slate-300">
        <span
          class="text-[11px] font-semibold uppercase tracking-[0.24em] text-slate-400"
        >
          {{ $t("ui.filters") }}
        </span>
        <label
          class="flex items-center gap-2 rounded-full border border-slate-800 bg-slate-900/60 px-3 py-1.5 text-xs font-semibold text-slate-200"
        >
          <input
            v-model="showMailbox"
            type="checkbox"
            class="h-3.5 w-3.5 text-red-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500/30"
          />
          {{ $t("types.mailbox") }}
        </label>
        <label
          class="flex items-center gap-2 rounded-full border border-slate-800 bg-slate-900/60 px-3 py-1.5 text-xs font-semibold text-slate-200"
        >
          <input
            v-model="showKiosk"
            type="checkbox"
            class="h-3.5 w-3.5 text-red-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500/30"
          />
          {{ $t("types.kiosk") }}
        </label>
      </div>

      <section
        class="grid gap-6 lg:grid-cols-[minmax(0,1.25fr)_minmax(0,0.75fr)]"
      >
        <div
          class="relative h-[80vh] overflow-hidden rounded-[20px] border border-slate-800 bg-linear-to-br from-slate-950 via-slate-900 to-slate-950 shadow-[0_30px_80px_rgba(15,23,42,0.6)]"
        >
          <ClientOnly>
            <MapComponent
              :markers="markers"
              :selected-marker-id="selectedPostId"
              @marker-select="handleMarkerSelect"
            />
            <template #fallback>
              <div class="h-full w-full animate-pulse bg-slate-900/80" />
            </template>
          </ClientOnly>
          <div
            v-if="pending"
            class="absolute left-4 top-4 rounded-full bg-slate-900/80 px-3 py-1.5 text-xs text-slate-100 ring-1 ring-white/10"
          >
            {{ $t("states.loadingPosts") }}
          </div>
          <div
            v-else-if="error"
            class="absolute left-4 top-4 rounded-full bg-slate-900/80 px-3 py-1.5 text-xs text-red-200 ring-1 ring-red-500/30"
          >
            {{ $t("states.loadFailed") }}
          </div>
        </div>

        <aside
          class="flex flex-col rounded-[20px] border border-slate-800 bg-slate-950/70 p-5 shadow-[0_30px_80px_rgba(15,23,42,0.45)]"
        >
          <div class="flex items-start justify-between gap-3">
            <div>
              <p
                class="text-xs font-semibold uppercase tracking-[0.24em] text-red-300"
              >
                {{ $t("details.title") }}
              </p>
              <h2 class="mt-2 text-lg font-semibold text-slate-50">
                {{
                  selectedPost ? selectedPost.name : $t("details.emptyTitle")
                }}
              </h2>
              <p class="mt-1 text-xs text-slate-400">
                {{
                  selectedPost
                    ? $t("details.subtitle")
                    : $t("details.emptySubtitle")
                }}
              </p>
            </div>
            <button
              v-if="selectedPost"
              type="button"
              class="rounded-full border border-slate-700 px-3 py-1 text-xs font-semibold text-slate-200 transition hover:border-red-400 hover:text-red-200"
              @click="clearSelection"
            >
              {{ $t("actions.clear") }}
            </button>
          </div>

          <div
            v-if="selectedPost"
            class="mt-5 flex flex-1 flex-col gap-4 overflow-hidden"
          >
            <div
              v-if="!selectedIsKiosk"
              class="rounded-2xl bg-slate-900/60 p-4"
            >
              <p
                class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-400"
              >
                {{ $t("details.address") }}
              </p>
              <p class="mt-2 text-sm text-slate-100">
                {{ selectedPost.address || "—" }}
              </p>
              <p class="mt-1 text-xs text-slate-400">
                {{ selectedPost.lat.toFixed(5) }},
                {{ selectedPost.lon.toFixed(5) }}
              </p>
            </div>
            <div v-else class="rounded-2xl bg-slate-900/60 p-4">
              <p
                class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-400"
              >
                {{ $t("details.coordinates") }}
              </p>
              <p class="mt-2 text-sm text-slate-100">
                {{ selectedPost.lat.toFixed(5) }},
                {{ selectedPost.lon.toFixed(5) }}
              </p>
            </div>

            <div class="rounded-2xl bg-slate-900/60 p-4">
              <p
                class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-400"
              >
                {{ $t("details.description") }}
              </p>
             <p class="mt-2 whitespace-pre-line text-sm text-slate-100">
                <template
                  v-for="(segment, index) in selectedDescriptionSegments"
                  :key="index"
                >
                  <a
                    v-if="segment.type === 'link'"
                    :href="segment.href"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="text-blue-400 underline hover:text-blue-300"
                  >
                    {{ segment.label }}
                  </a>
                  <span v-else>{{ segment.content }}</span>
                </template>
              </p>
            </div>

            <div
              class="grid gap-3 overflow-auto rounded-2xl bg-slate-900/60 p-4"
            >
              <div class="flex items-start justify-between gap-4">
                <p
                  class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-400"
                >
                  {{ $t("details.metadata") }}
                </p>
                <p class="text-xs text-slate-400">
                  {{ formatDateTime(selectedPost.createdAt) }}
                </p>
              </div>
              <div class="grid gap-2 text-sm text-slate-200">
                <div class="flex items-center justify-between gap-3">
                  <span class="text-slate-400">{{ $t("details.id") }}</span>
                  <span>{{ selectedPost.id }}</span>
                </div>
                <div class="flex items-center justify-between gap-3">
                  <span class="text-slate-400">{{ $t("details.type") }}</span>
                  <span>{{ typeLabel(selectedPost.type) }}</span>
                </div>
                <div class="flex items-center justify-between gap-3">
                  <span class="text-slate-400">{{
                    $t("details.lastConfirmed")
                  }}</span>
                  <span>{{
                    formatDateTime(selectedPost.lastConfirmedAt) ||
                    formatDateTime(selectedPost.createdAt) ||
                    "—"
                  }}</span>
                </div>
                <div
                  v-if="!selectedIsKiosk"
                  class="flex items-center justify-between gap-3"
                >
                  <span class="text-slate-400">{{ $t("details.zip") }}</span>
                  <span>{{ selectedPost.zipcode }}</span>
                </div>
                <div
                  v-if="!selectedIsKiosk"
                  class="flex items-center justify-between gap-3"
                >
                  <span class="text-slate-400">{{
                    $t("details.pickupTime")
                  }}</span>
                  <span>{{
                    formatOptional(selectedPost.pickupTime) || "—"
                  }}</span>
                </div>
                <div
                  v-if="!selectedIsKiosk"
                  class="flex items-center justify-between gap-3"
                >
                  <span class="text-slate-400">{{
                    $t("details.station")
                  }}</span>
                  <span>{{ formatOptional(selectedPost.station) || "—" }}</span>
                </div>
                <div
                  v-if="!selectedIsKiosk"
                  class="flex items-center justify-between gap-3"
                >
                  <span class="text-slate-400">{{ $t("details.stamp") }}</span>
                  <span>{{ formatOptional(selectedPost.stamp) || "—" }}</span>
                </div>
                <div class="flex items-center justify-between gap-3">
                  <span class="text-slate-400">{{ $t("details.status") }}</span>
                  <span>{{ statusLabel(selectedPost.status) || "—" }}</span>
                </div>
                <div
                  v-if="!selectedIsKiosk"
                  class="flex items-center justify-between gap-3"
                >
                  <span class="text-slate-400">{{ $t("details.format") }}</span>
                  <span>{{ formatLabel(selectedPost.format) || "—" }}</span>
                </div>
              </div>
            </div>

            <div
              v-if="selectedPost.pictures && selectedPost.pictures.length"
              class="rounded-2xl bg-slate-900/60 p-4"
            >
              <p
                class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-400"
              >
                {{ $t("details.pictures") }}
              </p>
              <ul class="mt-2 grid gap-2 text-sm text-slate-200">
                <li
                  v-for="(picture, index) in selectedPost.pictures"
                  :key="`${picture}-${index}`"
                >
                  <a
                    :href="picture"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="break-all text-red-200 hover:text-red-100"
                  >
                    {{ picture }}
                  </a>
                </li>
              </ul>
            </div>
          </div>

          <div
            v-else
            class="mt-6 flex flex-1 flex-col items-center justify-center gap-3 rounded-2xl border border-dashed border-slate-800 bg-slate-950/60 p-6 text-center text-sm text-slate-400"
          >
            <p class="text-base font-semibold text-slate-200">
              {{ $t("details.emptyTitleShort") }}
            </p>
            <p>{{ $t("details.emptyHint") }}</p>
          </div>
        </aside>
      </section>
    </div>
  </div>
</template>

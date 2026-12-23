<script setup lang="ts">
import ReconnectingWebSocket from "reconnecting-websocket";

type Poll = { id: string; question: string; mode?: string; choices: string[]; counts: number[]; open: boolean; responseCount?: number };
const config = useRuntimeConfig();
const poll = ref<Poll | null>(null);
const selected = ref<number | null>(null);
const connected = ref(false);
const showResults = ref(false);
const frozenPoll = ref<Poll | null>(null);
let clearResultTimer: ReturnType<typeof setTimeout> | undefined;
let socket: ReconnectingWebSocket | null = null;

onMounted(() => {
  const url = config.public.mementoWsUrl as string;
  if (!url) return;
  socket = new ReconnectingWebSocket(url);
  socket.addEventListener("open", () => (connected.value = true));
  socket.addEventListener("close", () => (connected.value = false));
  socket.addEventListener("message", ({ data }) => {
    try {
      const message = JSON.parse(data);
      if (message.type === "WELCOME") {
        poll.value = message.poll || null;
        selected.value = null;
      } else if (message.type === "POLL") {
        const nextPoll = message.value as Poll | null;
        if (poll.value?.open && nextPoll && !nextPoll.open) {
          frozenPoll.value = nextPoll;
          showResults.value = true;
          clearTimeout(clearResultTimer);
          clearResultTimer = setTimeout(() => {
            showResults.value = false;
            frozenPoll.value = null;
            poll.value = null;
          }, 3000);
        } else {
          poll.value = nextPoll;
          selected.value = null;
        }
      }
    } catch (error) {
      console.error("Invalid Memento3 message", error);
    }
  });
});

onBeforeUnmount(() => {
  socket?.close();
  clearTimeout(clearResultTimer);
});

const displayedPoll = computed(() => showResults.value ? frozenPoll.value : poll.value);
const choices = computed(() => displayedPoll.value?.choices ?? ["", "", ""]);
const winningChoices = computed(() => {
  const counts = frozenPoll.value?.counts ?? [];
  if (!counts.length) return [];
  const max = Math.max(...counts);
  return max > 0 ? counts.map((count, index) => count === max ? index : -1).filter((index) => index >= 0) : [];
});
const activeColors = ["#AC14CC", "#0072BC", "#F7941D"];
const emojiOnly = (value: string) => value.length <= 8 && !/[a-z0-9]/i.test(value);
const textResponse = ref("");

function vote(choice: number) {
  if (!socket || !poll.value?.open || socket.readyState !== WebSocket.OPEN) return;
  selected.value = choice;
  socket.send(JSON.stringify({ type: "VOTE", value: { poll: poll.value.id, choice } }));
}

function sendTextResponse() {
  if (!socket || !poll.value?.open || poll.value.mode !== "text" || socket.readyState !== WebSocket.OPEN) return;
  const response = textResponse.value.trim();
  if (!response) return;
  socket.send(JSON.stringify({ type: "POLL_RESPONSE", value: { poll: poll.value.id, response } }));
  textResponse.value = "";
}
</script>

<template>
  <section class="memento-poll" aria-live="polite">
    <p v-if="displayedPoll && !showResults" class="question">{{ displayedPoll.question }}</p>
    <form v-if="displayedPoll?.mode === 'text' && poll?.open && !showResults" class="text-response" @submit.prevent="sendTextResponse">
      <textarea v-model="textResponse" maxlength="1000" placeholder="Kirjuta vastus" aria-label="Vastus" />
      <button type="submit" class="send">Saada</button>
    </form>
    <p v-else-if="showResults && frozenPoll?.mode === 'text'" class="response-total">Vastuseid: {{ frozenPoll.responseCount || 0 }}</p>
    <button
      v-for="(choice, index) in (displayedPoll?.mode === 'text' ? [] : choices)"
      :key="`${displayedPoll?.id ?? 'idle'}-${index}`"
      type="button"
      :disabled="!poll?.open || showResults"
      :aria-pressed="selected === index"
      :class="{ selected: selected === index, winner: showResults && winningChoices.includes(index), idle: !displayedPoll, emoji: emojiOnly(choice) }"
      :style="{ backgroundColor: displayedPoll && !showResults ? activeColors[index] : undefined }"
      @click="vote(index)"
    >
      <span class="answer">{{ displayedPoll ? (showResults ? '' : choice) : '' }}</span>
      <span v-if="displayedPoll" class="count">{{ showResults ? (frozenPoll?.counts?.[index] ?? 0) : (displayedPoll.counts?.[index] ?? 0) }}</span>
    </button>
    <small v-if="!displayedPoll && !connected">Küsitlusega ühendumine…</small>
  </section>
</template>

<style scoped>
.memento-poll { display: grid; grid-template-columns: minmax(0, 1fr); gap: .5rem; padding: 1rem; color: #fff; background: #111; }
.question { margin: 0 0 .35rem; font-size: 1rem; }
button { position: relative; display: flex; box-sizing: border-box; width: 100%; aspect-ratio: auto; justify-content: space-between; align-items: center; min-height: 3.2rem; padding: .75rem 1rem; border: 0; border-radius: .65rem; color: #333; text-align: left; cursor: pointer; }
.answer { color: #444; font-size: 1rem; }
.emoji .answer { font-size: 2.5rem; line-height: 1; }
.count { min-width: 1.5rem; color: #222; text-align: center; font-size: .72rem; }
button.selected { outline: 2px solid #f7941d; }
button:disabled { cursor: default; }
.question, small { grid-column: 1 / -1; }
.text-response { display: grid; gap: .5rem; }
textarea { width: 100%; min-height: 5rem; box-sizing: border-box; padding: .75rem; resize: vertical; border: 0; border-radius: .65rem; background: #3c3c3c; color: #fff; font: inherit; }
textarea::placeholder { color: #777; }
button.send { justify-content: center; min-height: 2.5rem; background: #3c3c3c; color: #eee; }
.response-total { margin: 0; }
button.winner { background: #159447 !important; }
button.idle { background: #3c3c3c; min-height: 5rem; }
button:not(.winner):disabled { background: #3c3c3c !important; }
</style>

<script lang="ts">
  import Keyboard from "$lib/Keyboard.svelte";
  import { initMIDI } from "$lib/midi";

  // --- Web Audio setup ---
  const audioCtx = new (window.AudioContext)();
  let oscillators: Record<number, OscillatorNode> = {};

  function freqFromMidi(note: number) {
    return 440 * Math.pow(2, (note - 69) / 12);
  }

function noteOn(note: number) {
  if (oscillators[note]) return;

  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();

  // Start with gain at 0
  gain.gain.setValueAtTime(0, audioCtx.currentTime);

  osc.frequency.value = freqFromMidi(note);
  osc.type = "sine";

  osc.connect(gain).connect(audioCtx.destination);
  osc.start();

  // Smooth ramp up to 0.3 amplitude in 10ms
  gain.gain.linearRampToValueAtTime(0.3, audioCtx.currentTime + 0.01);

  oscillators[note] = { osc, gain };
  pressed.add(note);
}

function noteOff(note: number) {
  const node = oscillators[note];
  if (!node) return;

  const now = audioCtx.currentTime;

  // Ramp down over 0.05–0.1s for a smooth release
  node.gain.gain.cancelScheduledValues(now);
  node.gain.gain.setValueAtTime(node.gain.gain.value, now); // start from current value
  node.gain.gain.linearRampToValueAtTime(0, now + 0.08);

  // Stop oscillator after ramp finishes
  node.osc.stop(now + 0.08);

  delete oscillators[note];
  pressed.delete(note);
}


  // --- Track pressed keys for highlighting ---
  let pressed = new Set<number>();

  // --- MIDI handling ---
  let midiAccess: WebMidi.MIDIAccess | null = null;

  initMIDI((msg) => {
    const [status, note, velocity] = msg;
    if (status === 0x90 && velocity > 0) {
      noteOn(note);
    } else if (status === 0x80 || (status === 0x90 && velocity === 0)) {
      noteOff(note);
    }
  }).then((access) => (midiAccess = access));
</script>

<main>
  <h1>MIDI Keyboard</h1>
  <div class="keyboard-div">

    <Keyboard
    onKeyDown={noteOn}
    onKeyUp={noteOff}
    {pressed}
    />
  </div>
</main>

<style scoped>
.keyboard-div {
  display: flex;
  justify-content: center;
}
</style>

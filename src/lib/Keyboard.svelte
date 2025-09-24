<script lang="ts">
  export let onKeyDown: (note: number) => void;
  export let onKeyUp: (note: number) => void;
  export let pressed: Set<number> = new Set();

  const notes = [
    { name: "C", midi: 60, black: false },
    { name: "C#", midi: 61, black: true },
    { name: "D", midi: 62, black: false },
    { name: "D#", midi: 63, black: true },
    { name: "E", midi: 64, black: false },
    { name: "F", midi: 65, black: false },
    { name: "F#", midi: 66, black: true },
    { name: "G", midi: 67, black: false },
    { name: "G#", midi: 68, black: true },
    { name: "A", midi: 69, black: false },
    { name: "A#", midi: 70, black: true },
    { name: "B", midi: 71, black: false },
    { name: "C", midi: 72, black: false },
  ];
</script>

<div class="keyboard">
  {#each notes as note}
    <div
      class="key {note.black ? 'black' : 'white'} {pressed.has(note.midi) ? 'active' : ''}"
      on:mousedown={() => onKeyDown(note.midi)}
      on:mouseup={() => onKeyUp(note.midi)}
      on:mouseleave={() => onKeyUp(note.midi)}
    >
      {note.name}
    </div>
  {/each}
</div>

<style>
.keyboard {
  display: flex;
}
.key {
  width: 40px;
  height: 150px;
  border: 1px solid black;
  text-align: center;
  user-select: none;
  cursor: pointer;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  font-size: 0.8rem;
}
.white {
  background: white;
  z-index: 1;
}
.black {
  background: black;
  color: white;
  width: 30px;
  height: 100px;
  margin-left: -15px;
  margin-right: -15px;
  z-index: 2;
  position: relative;
}
.active.white {
  background: #aee1ff; /* light blue */
}
.active.black {
  background: #3399ff; /* brighter blue */
}
</style>

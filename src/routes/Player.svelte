<script lang='ts'>
    import { album } from '$lib/album.js';
    let searchString = 'search here';
    console.log(album);

    const arr1 = [1, 2, 3, 4];
    const arr2 = arr1.filter((num) => num > 2);
    console.log("this is arr2: ", arr2);


    for (let song of album) {
        console.log(song.id)
    }

    const filtered_album = album.filter((song) => song.id > 1);
    console.log("this is filtered album: ", filtered_album);
    
</script>

<button> 
    Play/Pause
</button>
<audio src="src/lib/BabyElephantWalk60.wav"></audio>

<div bind:textContent={searchString} contenteditable style="border: black solid 1px; padding: 5px; margin: 15px; width: 50%;">

</div>
<div>
    album{album[0].lyrics}album
</div>

hi{filtered_album}hi

{#each album as song}
    <span>{song.title}</span>
    <audio controls>
    <source src={song.url} type="audio/ogg">
    Your browser does not support the audio element.
    </audio>

{/each}




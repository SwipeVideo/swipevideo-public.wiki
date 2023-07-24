# SwipeVideo SaaS Embed Tag Usage Guide

## Usage

Embed tags into your website.
``` HTML
<script src="https://swipevideo.site/libs/embedcdn.js"></script>
<div class="sv-embed" data-cid="ca3e7b6b99"></div>
```

### Attributes

| name                    | description                           | value type | default value |
|-------------------------|---------------------------------------|------------|---------------|
| data-loop               | enable loop playback                  | boolean    | false         |
| data-muted              | disable audio playback                | boolean    | false         |
| data-titlevisibility    | display title bar                     | boolean    | true          |
| data-posterframe        | set poster frame index                | number     | 1             |
| data-allowfullscreen    | enable fullscreen mode                | boolean    | true          |
| data-playwithfullscreen | enable fullscreen playback            | boolean    | true          |
| data-scrollsync         | enable to rotate with scrolling       | boolean    | true          |
| data-screentap          | enable tap to toggle play and stop    | boolean    | true          |
| data-autoRotate         | enable automatic rotation             | boolean    | true          |
| data-allowdrawing       | enable hand drawing                   | boolean    | false         |
| data-looprotation       | enable loop viewpoint                 | boolean    | true          |

## Operater API
Example of use.
``` HTML
<script src="https://swipevideo.site/libs/embedcdn.js"></script>
<div class="sv-embed" data-cid="89550cebf6" data-ref="player" data-playwithfullscreen="false"></div>
<button onclick="play()">Play</button>
<button onclick="pause()">Pause</button>
<button onclick="rewind()">Rewind</button>
<style>
  .sv-embed {
    width: 400px;
  }
</style>
<script>
  var player = null;
  setTimeout(function() {
    swipevideo.refs.player.then(function(operater) {
      operater.one('play', function() {
        console.log('first play');
        this.on('play', () => {
          console.log('play');
        });
      })
      .on('pause', function() {
        console.log('pause');
      })
      .on('ended', function() {
        console.log('ended');
      })
      .on('setCurrentTime', function() {
        console.log(`setCurrentTime(${operater.currentTime})`);
      })
      .on('requestFullscreen', function() {
        console.log('requestFullscreen');
      });

      player = operater;
    });
  }, 100);

  var play = function() {
    player.play();
  }
  var pause = function() {
    player.pause();
  }
  var rewind = function() {
    player.currentTime -= 1;
  }
</script>
```

### Methods

| name               | description          |
|--------------------|----------------------|
| play               | Play                 |
| pause              | Pause                |
| requestFullscreen  | Enter fullscreen     |
| exitFullscreen     | Exit fullscreen      |

### Properties

| name          | description         |
|---------------|---------------------|
| currentTime   | Current time        |
| speed         | Playback speed      |
| muted         | If muted, it will be true |
| srcIndex      | Angle index         |

### Events

| name               | description                       |
|--------------------|-----------------------------------|
| play               | During playback                   |
| pause              | During pause                      |
| ended              | Upon reaching the end             |
| requestFullscreen  | When in fullscreen                |
| exitFullscreen     | When exiting fullscreen           |

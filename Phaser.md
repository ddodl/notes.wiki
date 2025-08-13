## image
* `this.add.image(x, y, texture)`
## rectangle
* `this.add.rectangle(10, 10, 100, 200)`
  * `.setOrigin(0)`
  * `.setStrokeStyle(2, 0x00ff00)`
  * `.setFillStyle(0x000000)`
## interactive
* `rect.setInteractive({ useHandCursor: true }).on("pointerdown", () => {})`
## timer
```
var timer = this.time.addEvent({
  delay: 500, // ms
  callback: callback,
  startAt: 500,
  loop: true,
});
```
* `timer.paused = true;`
## physics
* `.setCollideWorldBounds(true);`
* `grass.setBounce(1)`
* `scene.physics.add.existing(this)`
* `.body.setCircle(7, 27, 38)`
  * `.body.setCircle(5, 29, 40)`
* `this.physics.add.collider(objectsA, objectsB, callback);`
  * if no collision needed: `this.physics.add.overlap(objectsA, objectsB, callback);`
* `this.physics.add.group()`

## bitmap font
* `this.load.bitmapFont('pixelfont', 'assets/asdf.png', 'assets/asdf.xml');`
* `this.add.bitmapText(690, 100, 'pixelfont', "hello", 30)`
  * `.setTint(0x00ff00)`
## grid align
```
Phaser.Actions.GridAlign(cards, {
            width: 2,
            height: 2,
            cellWidth: G.cardSize.w + 10,
            cellHeight: G.cardSize.h + 10,
            x: 10,
            y: 10,
        })
```
## changing scene
* `this.scene.start("BattleScene")`
* `this.cameras.main.setBackgroundColor(0x00ff00);`
## container custom class
* `const container = this.add.container()`
```
class Card extends Phaser.GameObjects.Container {
    constructor(scene, x, y, card) {
        super(scene, x, y)
```
# multi
* playit gg


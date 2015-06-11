# How to create a Blockly toolbox for an exercise
The toolbox need a json file at the same place as _nameExercise_Entity.blockly (\src\lessons\welcome\summative of the generated .jar of PLM core).
You can look the Moria toolbox for structure exemple, it look like :

```javascript
[{
    "name": "Buggle",
    "blocks": [{
        "type": "buggle_facingWall"
                    }]
                }, {
    "name": "Logic",
    "blocks": [{
        "type": "controls_if"
                    }, {
        "type": "newlogic_operation"
                    }, {
        "type": "logic_negate"
                    }]
                }, {
    "name": "Loops",
    "blocks": [{
        "type": "controls_whileUntil"
                    }]
                }, {
    "name": "Move",
    "blocks": [{
        "type": "move_forward"
                    }, {
        "type": "move_backward"
                    }, {
        "type": "turn_right"
                    }, {
        "type": "turn_left"
                    }, {
        "type": "turn_back"
                    }]
                }, {
    "name": "World",
    "blocks": [{
        "type": "world_baggle_ground"
                    }, {
        "type": "world_baggle_pickup"
                    }, {
        "type": "world_baggle_drop"
                    }]
}]
````

The "name" is the section name and "blocks" its content. Each blocks are represent by their "type". The type of the forward block is "move_forward".
# Emitter
To be able to see something in our rendering we need to add at least one emitter to our scene.

## Point light (type="point")
### Description

### Properties
| Parameter     | Type          | Description              |
| ------------- |:-------------:| ------------------------:|
| sampleCount   | integer       | The number of samples.   |

### Code example
```xml
<sampler type="independent">
	<integer name="sampleCount" value="64"/>
</sampler>
```

## Area light (type="area")
## distant disk (type="distantdisk")
## Spot light (type="spotLight")
## Environment map (type="envMap")

# ToDo
Add maybe more samplers e.g. Stratified sampler
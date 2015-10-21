# Sample generators
For numerical approximation of high dimensional integral we need sample generators to produce samples in the unit square. Every scene needs at least one sampler.

## Independent sampler (type="independent")
### Description
This sampler is the most basic generator, it creates uniform distributed samples independent of each other.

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

# ToDo
Add maybe more samplers e.g. Stratified sampler
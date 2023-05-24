The custom data JSON file can be used to add personal items to certain UI lists. The path to the file can be set in the [addon preferences](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Addon-preferences).

# Data
The addon expects a specific structure to be found in the JSON. The specific sections must be named as required, and placed in the root object of the JSON file.

## `proxies`
Section to define personal items for the [Common Proxies](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-proxy#common-proxies) list. The key value is the name that will be shown in the list, the value is the path to the proxy model.
```json
"proxies": {
	"Personal proxy 1": "path/to/proxy_1.p3d",
	"Presonal proxy 2": "path/to/proxy_2.p3d"
}
```

## `namedprops`
Section to define personal items for the [Common Named Properties](https://github.com/MrClock8163/Arma3ObjectBuilder/wiki/Properties:-LOD#common-named-properties) list.
The key is the name of the named property, the value is the value of the named property.
A list of named properties supported by the engine can be found on the [Community Wiki](https://community.bistudio.com/wiki/Arma_3:_Named_Properties).

```json
"namedprops": {
	"property_1": "value_1",
	"property_2": "value_2"
}
```

# Example

```json
{
	"proxies": {
		"Personal proxy 1": "path/to/proxy_1.p3d",
		"Presonal proxy 2": "path/to/proxy_2.p3d"
	},
	"namedprops": {
		"property_1": "value_1",
		"property_2": "value_2"
	}
}
```
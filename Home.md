Welcome to the vasistas wiki!

# Objets
[Photo](#photo)

# Photo
Exemple d'objet Photo :

```javascript
{
	offsetXMax: 1250,
	offsetYMax: 938,
	directionMin: 265.559861911151,
	angle: 76.1786924567,
	zoomed: false,
	position: new google.maps.LatLng(-18.92348100124909, 47.53185215892805),
	anchor: null,
}
```

# Zone
Zone délimitée par des marqueurs (Place)

```javascript
var zone = new Zone({
	title: "Lac Andavamamba",
	photo: photo,
	map: map,
	places: [
		{lat: -18.92272904448327, lng: 47.51513010237726, x:250, y:417, name: '272.72°'},
		{lat: -18.922525,         lng: 47.513096,         x:250, y:382, name: '273.08°'},
		{lat: -18.921863,         lng: 47.513420,         x:318, y:384, name: '275.30°'},
		{lat: -18.92203160367950, lng: 47.51522911314079, x:327, y:415, name: '275.26°'}
	]
});
```

## Photo.getX(offsetX)
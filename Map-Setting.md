when we use the `ansyn-imagery-view` tag we must pass him a settings object<br>
the structure of this object is:
```typescript
{
    id: string; // id for our map
    worldView: {
       mapType: string; // the name of our map.
       sourceType: string; // the name of our source provider.
};
    data: {
      position: MapPosition;
}
    flags: {
        displayLayers?: boolean;
    };
}
```

* more details about [MapPosition](https://github.com/AnSyn/ansyn/wiki/Map-position)
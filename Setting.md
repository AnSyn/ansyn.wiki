when we use the `ansyn-imagery-view` tag we must pass him a settings object<br>
the structure of this object is:
```typescript
{
    id: string;
    worldView: {
       mapType: string;
       sourceType: string;
};
    data: {
      position: {
        {
          type: "Polygon";
          coordinates: number[][];
     }
   }
}
    flags: {
        displayLayers?: boolean;
    };
}
```
* **id:** id for our map
* **mapType:** the name of our map.
* **sourceType:** the name of our source provider.
* **coordinates:** an array of [lat, lng] that represent the polygon our map will open to.(first and last item must be the same)
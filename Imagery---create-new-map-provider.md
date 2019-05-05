let's create a new map provider that we can supply to our imagery module.
### prerequisites
* you need an app as describe [here](https://github.com/AnSyn/imagery-implementation/blob/master/README.md) <br>
 or you can `git clone https://github.com/AnSyn/imagery-implementation.git`
* install cesium `npm i cesium`
## Create our new provider
### we create a new map provider for Cesium with OSM source provider
#### Step 1
Create a new directory called `cesium`
#### Step 2
create a new file `cesium/cesium-projection.service.ts` and inside do the following:
```typescript
import { Injectable } from '@angular/core';
import { BaseImageryMap, CommunicatorEntity, ProjectionService } from '@ansyn/imagery';
import { Observable, of } from 'rxjs';
import { FeatureCollection, GeometryObject, Point } from 'geojson';

@Injectable({
  providedIn: 'root'
})
export class CesiumProjectionService extends ProjectionService  {

  projectAccurately(point: Point, map: BaseImageryMap): Observable<Point> {
    return this.projectApproximately(point, map);
  }

  projectAccuratelyToImage<Position>(point: Point, map: BaseImageryMap): Observable<Point> {
    return of(point);
  }

  projectApproximatelyToImage<olGeometry>(point: Point, map: BaseImageryMap): Observable<Point> {
    return of(point);
  }

  projectApproximately(point: Point, map: BaseImageryMap): Observable<Point> {
    return of(point);
  }

  projectApproximatelyFromProjection(point: Point, sourceProjection: string, destProjection: string): Observable<Point> {
    return of(point);
  }

  projectCollectionAccuratelyToImage(featureCollection: any, map: BaseImageryMap): Observable<any> {
    return this.projectCollectionApproximatelyToImage(featureCollection, map);
  }

  projectCollectionAccurately(features: any, map: BaseImageryMap): Observable<any> {
    return this.projectCollectionApproximately(features, map);
  }

  projectCollectionApproximatelyToImage<olFeature>(featureCollection: any, map: BaseImageryMap): Observable<any> {
    return of(featureCollection);
  }

  projectCollectionApproximately<olFeature>(features: FeatureCollection<GeometryObject> | any, map: BaseImageryMap): Observable<any> {
    return of(features);
  }

  getProjectionProperties(communicator: CommunicatorEntity, annotationLayer: any, feature: any, overlay: any): Object {
    return undefined;
  }
}
```
#### Step 3
create a new file `cesium/cesium-layer.ts` and edit it content to:
```typescript

export enum ISceneMode {
  COLUMBUS_VIEW = 'COLUMBUS_VIEW',
  MORPHING = 'MORPHING',
  SCENE2D = 'SCENE2D',
  SCENE3D = 'SCENE3D'
}

export class CesiumLayer {
  constructor(public layer: any,
              public mapProjection: any = null,
              public terrainProvider: any = null,
              public sceneMode: ISceneMode = ISceneMode.SCENE2D,
              public removePrevLayers = false) {

  }
}
```
#### Step 4
create a new file `cesium/cesium-map.ts` and inside do the following:
1. declare on a const name `Cesium`.
2. create class `CesiumMap` that inherit from BaseImageryMap and decorate it with `@ImageryMap`.
3. inherit all the functions from BaseImageryMap.
4. declare on 3 class variables `mapObject` `element` `_moveEndListener`
5. inject CesiumProjectionService inside theconstructor and declare it in deps
your `cesium/cesium-map.ts` file should look like this:
```typescript
import {BaseImageryMap, ImageryMap, ImageryMapExtent, ImageryMapPosition} from '@ansyn/imagery';
import {GeoJsonObject, Point} from 'geojson';
import {CesiumProjectionService} from './cesium-projection.service';
import {Observable} from 'rxjs';

declare const Cesium: any;

@ImageryMap({
  mapType: 'CesiumMap',
  deps: [CesiumProjectionService]
})
export class CesiumMap extends BaseImageryMap<any> {
 element: HTMLElement;
 _moveEndListener;

 constructor(protected projectionService: CesiumProjectionService) {
    super();
  }
  initMap(element: HTMLElement, shadowNorthElement: HTMLElement, shadowDoubleBufferElement: HTMLElement, layer?: any, position?: ImageryMapPosition)
    : Observable<boolean> {
    return undefined;
  }
 getCenter(): Observable<Point> {
    return undefined;
  }

 setCenter(center: Point, animation: boolean): Observable<boolean> {
    return undefined;
  }
  resetView(layer: any, position: ImageryMapPosition, extent?: ImageryMapExtent, useDoubleBuffer?: boolean): Observable<boolean> {
    return undefined;
  }
  addGeojsonLayer(data: GeoJsonObject): any {
  }

  addLayer(layer: any): void {
  }

  addLayerIfNotExist(layer: any): any {
  }

  dispose(): void {
  }

  getLayers(): any[] {
    return [];
  }

  getPosition(): Observable<ImageryMapPosition> {
    return undefined;
  }

  getRotation(): number {
    return 0;
  }

  removeLayer(layer: any): void {
  }

  setPosition(position: ImageryMapPosition): Observable<boolean> {
    return undefined;
  }

  setRotation(rotation: number): void {
  }

  toggleGroup(groupName: string, newState: boolean): any {
  }

  updateSize(): void {
  }

}
```

#### Step 5
create a new file `cesium/cesium-OSM-source-proveider.ts` and inside do the following:
1. declare on a const name `Cesium`.
2. create class that inherit from BaseMapSourceProvider and decorate it with `@ImageryMapSource`
3. implement the `create` function with the following
``` typescript
protected create(metaData: any): Promise<any> {
		const cesiumOsmLayer = Cesium.createOpenStreetMapImageryProvider({ url: 'https://a.tile.openstreetmap.org/' });
		const layer = new CesiumLayer(cesiumOsmLayer);
		return Promise.resolve(layer);
	}
```
your `cesium/cesium-OSM-source-proveider.ts` file should look like this:
```typescript
import { BaseMapSourceProvider, ImageryMapSource, IBaseImageryMapConstructor} from '@ansyn/imagery';
import {CesiumLayer} from './cesium-layer';
import {CesiumMap} from './cesium-map';

declare const Cesium: any;

@ImageryMapSource({
  supported: [CesiumMap],
  sourceType: 'OSM'
})
export class CesiumOsmSourceProvider extends BaseMapSourceProvider {
  readonly supported: IBaseImageryMapConstructor[];

  protected create(metaData: any): Promise<any> {
    const cesiumOsmLayer = Cesium.createOpenStreetMapImageryProvider({ url: 'https://a.tile.openstreetmap.org/' });
    const layer = new CesiumLayer(cesiumOsmLayer);
    return Promise.resolve(layer);
  }
}
```
#### Step 6
update the following functions inside `cesium/cesium-map.ts`:
```typescript
initMap(element: HTMLElement, shadowElement: HTMLElement, shadowDoubleBufferElement: HTMLElement, layer: any, position?: ImageryMapPosition): Observable<boolean> {
   this.element = element;
   return this.resetView(layer, position);
}
getCenter(): Observable<Point> {
    const viewer = this.mapObject;
    const windowPosition = new Cesium.Cartesian2(viewer.container.clientWidth / 2, viewer.container.clientHeight / 2);
    const pickRay = viewer.scene.camera.getPickRay(windowPosition);
    const pickPosition = viewer.scene.globe.pick(pickRay, viewer.scene);
    const pickPositionCartographic = viewer.scene.globe.ellipsoid.cartesianToCartographic(pickPosition);
    const long = toDegrees(pickPositionCartographic.longitude);
    const lat = toDegrees(pickPositionCartographic.latitude);
    const point: Point = {
      type: 'Point',
      coordinates: [long, lat]
    };
    return of(point);
  }
setCenter(center: Point, animation: boolean): Observable<boolean> {
    const currentPosition = this.mapObject.camera.positionCartographic;

    const extentFeature = feature(center);
    const collection: any = featureCollection([extentFeature]);
    return this.projectionService.projectCollectionAccuratelyToImage(collection, this).pipe(
      map((geoJsonFeature: any) => {
        const geoJsonCenter = geoJsonFeature.features[0].geometry.coordinates;
        this.mapObject.camera.flyTo({
          destination: Cesium.Cartesian3.fromDegrees(geoJsonCenter[0], geoJsonCenter[1], currentPosition.height)
        });
        return true;
      })
    );
  }
resetView(layer: CesiumLayer, position: ImageryMapPosition, extent?: ImageryMapExtent): Observable<boolean> {
		if (!this.mapObject || (layer.mapProjection && this.mapObject.scene.mapProjection.projectionName !== layer.mapProjection.projectionName)) {
			return this.createMapObject(layer).pipe(
				mergeMap((isReady) => {
					if (extent) {
						return this.fitToExtent(extent);
					}
					return this.setPosition(position);
				}))
		}
		;

		// else
		const imageryLayers = this.mapObject.imageryLayers;

		if (layer.removePrevLayers) {
			imageryLayers.removeAll(false);
		}

		imageryLayers.addImageryProvider(layer.layer);
		if (layer.terrainProvider) {
			this.mapObject.terrainProvider = layer.terrainProvider;
		}

		if (layer.sceneMode) {
			let cesiumSceneMode = this.getCesiumSceneMode(layer.sceneMode);
			this.mapObject.scene.mode = cesiumSceneMode;
		}

		if (extent) {
			return this.fitToExtent(extent);
		}
		return this.setPosition(position);
	}
public dispose() {
		this.removeAllLayers();
		this.internalDestroyCesium();
	}

initListeners() {
    this._moveEndListener = () => {
      this.getPosition().pipe(take(1)).subscribe(position => {
        if (position) {
          this.positionChanged.emit(position);
        }
      });
    };

    this.mapObject.camera.moveEnd.addEventListener(this._moveEndListener);
  }

  createMapObject(layer: CesiumLayer): Observable<boolean> {
    let cesiumSceneMode = this.getCesiumSceneMode(layer.sceneMode);
    if (this.mapObject) {
      if (!layer.sceneMode) {
        cesiumSceneMode = this.mapObject.scene.mode;
      }
      this.internalDestroyCesium();
    }

    if (layer.mapProjection) {
      return fromPromise(layer.mapProjection.readyPromise).pipe(
        map(() => {
          const viewer = new Cesium.Viewer(this.element, {
            mapProjection: layer.mapProjection,
            sceneMode: cesiumSceneMode,
            imageryLayers: [layer.layer],
            baseLayerPicker: true
          });

          viewer.scene.globe.baseColor = Cesium.Color.BLACK;
          this.mapObject = viewer;
          this.mapObject.imageryLayers.addImageryProvider(layer.layer);
          this.initListeners();
          return true;
        })
      );
    } else {
      const viewer = new Cesium.Viewer(this.element, {
        sceneMode: cesiumSceneMode,
        imageryLayers: [layer.layer],
        baseLayerPicker: true
      });

      // Set the global imagery layer to fully transparent and set the globe's base color to black
      // const baseImageryLayer = viewer.imageryLayers.get(0);
      // baseImageryLayer.alpha = 0.0;
      viewer.scene.globe.baseColor = Cesium.Color.BLACK;
      this.mapObject = viewer;
      return of(true);
    }
  }

  getCesiumSceneMode(sceneMode: ISceneMode): any {
    switch (sceneMode) {
      case ISceneMode.COLUMBUS_VIEW: {
        return Cesium.SceneMode.COLUMBUS_VIEW;
      }
      case ISceneMode.MORPHING: {
        return Cesium.SceneMode.MORPHING;
      }
      case ISceneMode.SCENE2D: {
        return Cesium.SceneMode.SCENE2D;
      }
      case ISceneMode.SCENE3D: {
        return Cesium.SceneMode.SCENE3D;
      }
      default: {
        console.warn('un supported scene mode ', sceneMode);
        return Cesium.SceneMode.SCENE2D;
      }
    }
  }

  _imageToGround({x, y}: { x: number, y: number }) {
    const position = this.mapObject.camera.getPickRay({x, y});
    const cartesian = this.mapObject.scene.globe.pick(position, this.mapObject.scene);
    if (cartesian) {
      const cartographic = Cesium.Cartographic.fromCartesian(cartesian);
      const longitude = Cesium.Math.toDegrees(cartographic.longitude);
      const latitude = Cesium.Math.toDegrees(cartographic.latitude);
      return [longitude, latitude];
    } else {
      throw new Error('Empty Point');
    }
  }

  internalSetPosition(extentPolygon: Polygon): Observable<boolean> {
    const extentFeature = feature(extentPolygon);
    const collection: any = featureCollection([extentFeature]);
    return this.projectionService.projectCollectionAccuratelyToImage(collection, this).pipe(
      map((geoJsonFeature: any) => {
        const geoJsonExtent = geoJsonFeature.features[0].geometry;
        const rec = [...geoJsonExtent.coordinates[0][0], ...geoJsonExtent.coordinates[0][2]];
        this.mapObject.camera.setView({
          destination: Cesium.Rectangle.fromDegrees(...rec)
        });
        return true;
      })
    );
  }

  internalDestroyCesium() {
    if (this.mapObject) {
      this.mapObject.camera.moveEnd.removeEventListener(this._moveEndListener);
      this.mapObject.destroy();
    }
  }
removeAllLayers(): void {

  }

```
#### Step 7
replace the provider inside ImageryModule in `app.module.ts`
```typescript
...
ImageryModule.provide({
      maps: [CesiumMap],
      plugins: [],
      mapSourceProviders: [CesiumOsmSourceProvider]
    }),
  ],
  providers: [
    {
      provide: MAP_PROVIDERS_CONFIG,
      useValue: {
        CesiumMap: {
          defaultMapSource: 'OSM'
        }
      }
    },
    {
      provide: MAP_SOURCE_PROVIDERS_CONFIG,
      useValue: {
        OSM: { }
      }
    }
  ]
...
```
#### Step 8
change our Settings.mapType prop in `app.component.ts` to `CesiumMap`

#### Step 9
in `angular.json` file add to `projects.YOUR_PROJECT_NAME.architect.build.options.assets` this object
```json
{
    "glob": "**/*",
    "input": "node_modules/cesium/Build/Cesium",
     "output": "/assets/Cesium"
},
```
and to `projects.YOUR_PROJECT_NAME.architect.build.options.scripts` the string
`"node_modules/cesium/Build/Cesium/Cesium.js"`

you may need to rebuild you project.

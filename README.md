# Hi, I'm Ermal Baki

I'm a software engineering student in North Macedonia. I build web applications with Java, Spring Boot and React. Lately I've also been exploring how geometry shows up in 3D editing and route planning.

[Portfolio](https://ermalbaki.com/) · [LinkedIn](https://www.linkedin.com/in/ermal-baki/) · [Email](mailto:contact@ermalbaki.com)

## Selected projects

### [WebGL Modeler](https://github.com/ErmalMC/webgl-modeler) · TypeScript and Three.js

Pull a face out of a cube and the editor builds the connecting walls as you drag. I separated the mesh operations from the pointer controls so I could test the geometry independently. A shared history lets you undo your last edit even after switching tools.

[How extrusion works](https://github.com/ErmalMC/webgl-modeler/blob/main/docs/extrude.md) · [Undo and redo across tools](https://github.com/ErmalMC/webgl-modeler/blob/main/docs/history.md)

### [BetterRoads](https://github.com/ErmalMC/betterroads) · Dart and Flutter

BetterRoads weighs distance against the sharpness of turns. A slightly longer route can win if it avoids enough tight bends.

[Watch the routing demo](https://drive.google.com/file/d/1sumzfV3SQMA57QywKXruDFFeJSWZNOOW/view) · [Explore the Flutter app](https://github.com/ErmalMC/betterroads/tree/main/lib)

### [Earthquake Dashboard](https://github.com/ErmalMC/earthquake_dashboard) · Spring Boot, MongoDB and React

The dashboard lets you filter earthquake reports by magnitude and time. The integration tests check how the API handles timeouts and invalid records, and whether refreshing the feed creates duplicates.

[Read the integration tests](https://github.com/ErmalMC/earthquake_dashboard/blob/master/backend/src/test/java/com/ermal/backend/service/EarthquakeServiceIntegrationTest.java) · [Explore the Kubernetes setup](https://github.com/ErmalMC/earthquake_dashboard/tree/master/k8s)

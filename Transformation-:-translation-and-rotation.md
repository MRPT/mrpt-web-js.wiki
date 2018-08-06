The meshes in the library are derived from <b>THREE.Mesh</b> in most cases. And the matrix transformations, for translation and rotation of objects applies.Read more about [matrix transformations](https://threejs.org/docs/#manual/introduction/Matrix-transformations)
```javascript
cyl = new MRPTLIB.model.CCylinder();
m = new THREE.Matrix4();
m.setPosition(new THREE.Vector3(x,y,z));
m.setRotationFromQuaternion(quaternion);
cyl.applyMatrix(m);
```

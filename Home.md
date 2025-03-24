IfcOpenShell (3D Repo Fork)
===========================

This is a fork of IfcOpenShell for use by [3drepobouncer](https://github.com/3drepo/3drepobouncer).

It currently tracks 0.8.0.

### Changes (Latest)

None (current fixes are merged upstream)

Problems we are aware of but will not fix:

1. HDF5 caching won't work default materials: https://github.com/IfcOpenShell/IfcOpenShell/issues/6340
2. PropertySetDefinitionSets are not supported: https://github.com/IfcOpenShell/IfcOpenShell/issues/6330
3. [IfcRelDefinesByObject](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/FINAL/HTML/schema/ifckernel/lexical/ifcreldefinesbyobject.htm) does not take the RelatingObject's Representations.

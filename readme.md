## CLIJ2 Add Scalar Plugin

This repository contains a CLIJ2 plugin implementation in:

- [AddScalar.java](src/main/java/com/wangyuer1/clijplugin/AddScalar.java)
- [add_scalar.cl](src/main/java/com/wangyuer1/clijplugin/add_scalar.cl)

## Build

```bash
mvn -DskipTests package
```

## Optional Fiji deployment

You do not need to hardcode your Fiji path in `pom.xml`.  
Provide it only when installing:

```bash
mvn -Dscijava.app.directory="C:/path/to/Fiji.app" install
```

## Minimal macro test

After installation, restart Fiji and run:

```java
run("CLIJ2 Macro Extensions", "cl_device=");
Ext.CLIJ2_help("addScalar");
```

Expected log output includes:

```java
Ext.CLIJ2_addScalar(Image source, Image destination, Number scalar);
```

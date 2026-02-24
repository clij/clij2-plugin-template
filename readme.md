## CLIJ2 Template (ueda lab)

This repository is a clean template for ueda lab members to build new CLIJ2 plugins.  
It includes a working add-scalar example operation as a starting point.

Current example files:

- [AddScalar.java](src/main/java/org/uedalab/clij/AddScalar.java)
- [add_scalar.cl](src/main/java/org/uedalab/clij/add_scalar.cl)

## Build

```bash
mvn -DskipTests package
```

## Optional Fiji deployment

Use CLI argument override instead of hardcoding local paths:

```bash
mvn -Dscijava.app.directory="C:/path/to/Fiji.app" install
```

## How to rename this template for a new plugin

1. Update `pom.xml`: `groupId`, `artifactId`, `name`, `description`.
2. Rename Java package folder and `package` declaration (currently `org.uedalab.clij`).
3. Rename the plugin class (currently `AddScalar`) and update [plugins.config](src/main/resources/plugins.config).
4. Rename macro function name in `@Plugin(... name = "CLIJ2_addScalar")` if needed.
5. Rename OpenCL file (currently `add_scalar.cl`) and the filename used in `clij2.execute(...)`.
6. Update the macro help test pattern shown below.

## Minimal macro test

```java
run("CLIJ2 Macro Extensions", "cl_device=");
Ext.CLIJ2_help("addScalar");
```

Expected signature includes:

```java
Ext.CLIJ2_addScalar(Image source, Image destination, Number scalar);
```

<details>
<summary>Attribution</summary>

This template is derived from the CLIJ2 plugin template project.  
See [NOTICE](NOTICE) and [LICENSE](LICENSE) for attribution and licensing details.

</details>

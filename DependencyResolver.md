FAST v2.0.0+ comes with the support for resolving remote dependencies with [Apache Maven Artifact Resolver](https://maven.apache.org/resolver/).

> NOTE: Gradle Resolver will use the same configuration as MavenResolver.

### 🧡 Default Repositories
1. [Maven Central](https://repo1.maven.org/maven2/)
2. [Google Maven](https://maven.google.com/web/m_index.html)
3. `Maven Local`

### ❓️ How to add custom repositories?
If the library you want to use is not available in [default repositories](https://github.com/jewelshkjony/fast-cli/wiki/MavenResolver#-default-repositories), add them in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) by specifying their URLs like below:

```yaml
repositories:
- https://jitpack.io/
- https://jcenter.bintray.com/
```

### ❓️ How to use remote dependencies?
Before adding any libraries make sure that the repositories is present in [default repositories](https://github.com/jewelshkjony/fast-cli/wiki/MavenResolver#-default-repositories) or you've added the custom repo [here](https://github.com/jewelshkjony/fast-cli/wiki/MavenResolver#%EF%B8%8F-how-to-add-custom-repositories).

Including remote dependencies into your project is super easy. See example below:

```yaml
dependencies:
- com.startapp:inapp-sdk:5.1.0
- androidx.viewpager2:viewpager2:1.0.0
```

* ⚠️ To resolve these libraries and their transitive dependencies into your project, you should perform `fast sync`.
* These libraries will be included as **runtime** dependencies.

### 👨‍💻 Resolving Compile-time dependencies
Before adding any libraries make sure that the repositories is present in [default repositories](https://github.com/jewelshkjony/fast-cli/wiki/MavenResolver#-default-repositories) or you've added the custom repo [here](https://github.com/jewelshkjony/fast-cli/wiki/MavenResolver#%EF%B8%8F-how-to-add-custom-repositories).

Compile-time dependencies will not be included with the extension. But these may be required during compilation process. See example below:

```yaml
compile_time:
- androidx.browser:browser:1.0.0
```

* ⚠️ You should perform `fast sync`.

### 🚫 Exclusion
Define dependencies those are should be skipped during resolving. See example below:

```yaml
excludes:
- androidx.tracing:tracing:1.0.0
- org.jetbrains.kotlin:kotlin-stdlib:*
```

* ⚠️ You should perform `fast sync`.
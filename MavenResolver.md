FAST v2.0.0+ comes with the support for resolving remote dependencies with [Apache Maven Artifact Resolver](https://maven.apache.org/resolver/).

### 🧡 Default Repositories
1. [Maven Central](https://repo1.maven.org/maven2/)
2. [Google Maven](https://maven.google.com/web/m_index.html)
3. [JCenter](https://jcenter.bintray.com/)
4. [JitPack](https://jitpack.io/)

### ❓️ How to add custom repositories?
If the library you want to use is not available in [default repositories](https://github.com/jewelshkjony/fast-cli/wiki/_new#-default-repositories), add them in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) by specifying their URLs like below:

```yaml
repositories:
- https://repo.spring.io/plugins-release/
```

### ❓️ How to use remote dependencies?
Before adding any libraries make sure that the repositories is present in [default repositories](https://github.com/jewelshkjony/fast-cli/wiki/_new#-default-repositories) or you've added the custom repo [here](https://github.com/jewelshkjony/fast-cli/wiki/_new#%EF%B8%8F-how-to-add-custom-repositories).

Including remote dependencies into your project is super easy. See example below:

```yaml
dependencies:
- androidx.viewpager2:viewpager2:1.0.0
- com.startapp:inapp-sdk:5.1.0
```

⚠️ To resolve these libraries and their transitive dependencies into your project, you should perform `fast sync`.
# Git 分支合并与推送

## 合并操作流程

1. **建分支前先拉新**：在 `main` 分支先拉取（Pull）最新代码，再基于它新建并切换到 `dyx_dev` 分支。
2. **提交并同步主分支**：在 `dyx_dev` 写完代码后，先提交（Commit）再推送（Push）；然后切到 `main` 分支拉取（Pull）最新代码。
3. **在自己分支解冲突**：切回 `dyx_dev` 分支，把 `main` 合并到 `dyx_dev` → 解决冲突（并本地测试通过）→ 再推送（Push） `dyx_dev`。
4. **最终合入 `main`（看公司规定二选一）**：
   - 4.1 **本地合并模式**：切回 `main`（顺手再拉一下防撞车）→ 把 `dyx_dev` 合并到 `main` → 推送（Push） `main`。
   - 4.2 **PR / MR 模式**：不做第 4 步本地合并，第 3 步推完 `dyx_dev` 后，直接去公司代码平台网页上发起 `dyx_dev` → `main` 的合并请求（PR / MR）。



## 那要是我合并的过程中有人也在合并，然后最终推送`main`的时候有问题怎么办？

问得太好了！这在多人协作里确实会遇到，但完全不用慌——**Git 天生有防覆盖保护，不会让你把同事代码冲掉。**

### 发生这种情况时会怎样？

如果你刚准备推送 `main`，同事比你早一秒把代码推上去了，Git 会直接拦截你的推送，IDEA 会弹出一个 **“推送被拒绝（Push Rejected）”** 的提示框。

### 正确的处理步骤（30 秒搞定）：

1. **点弹窗里的“合并（Merge）”**（或者关掉弹窗，在 `main` 分支再点一次 **更新项目 / Pull `↙`**），把同事刚推上去的新代码拉下来。
2. 接下来只有两种情况：
   - **没冲突（最常见）**：Git 自动帮你把同事的新代码合进来，此时你**再点一次推送（Push）**就成功了。
   - **刚好改了同一行有冲突**：IDEA 会再次弹出你刚才已经练熟的**冲突解决三栏窗口** → 按刚才的方法解决并点 **应用** → 自测没问题 → 再点 **推送（Push）**。

---

### 记住两条保命铁律：

1. **绝对不要点“强制推送（Force Push / `git push -f`）”！** 强制推送会直接把同事刚推上去的代码覆盖抹掉，团队协作里千万别碰这个按钮。
2. **如果公司用 PR / MR（网页合并）模式**：其实根本不用担心抢 `main` 推送的问题——如果同事先合进去了导致你的 PR 变红提示冲突，你只要回本地再做一遍 **“拉最新 `main` → 合到 `dyx_dev` 解冲突 → 推 `dyx_dev`”**，网页上的 PR 就会自动变绿恢复可合并。





# SpringBoot项目发布流程

## 流程总结 

常见的**单机 Docker 部署流程**。

1. **本地打包**：通过 `mvn clean package` 生成 JAR 包。
2. **上传服务器**：上传 JAR 包、Dockerfile、compose.yml。
3. **构建镜像**：通过 Dockerfile 将 JAR 包和 Java 运行环境打包成 Docker 镜像。
4. **启动容器**：通过 compose.yml 启动并管理容器。
5. **验证服务**：访问接口，确认部署成功。

其中第 3、4 步可以合并成一条命令：

```bash
docker compose up -d --build
```

企业级 CI/CD 流程通常会在构建服务器上生成镜像并推送到镜像仓库，部署服务器只负责拉取镜像和启动容器。



## 实操

### 实操总结

**在服务器的 `/opt/java-test` 里执行部署命令，Java 程序在容器的 `/app` 里运行。** 不用在服务器上创建 `/app`。

#### 1. 文件放哪里？

首次在服务器上执行 `mkdir -p /opt/java-test/target`，再把本地打包好的 JAR 和两个配置文件上传到对应位置。

```text
/opt/java-test/
├── Dockerfile
├── compose.yml
└── target/
    └── app.jar
```

#### 2. 两个配置文件怎么写？

**Dockerfile** 决定镜像里装什么、容器启动时运行什么。

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/app.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

- `WORKDIR /app` 指定容器内部的工作目录。
- `COPY` 在构建时把服务器上的 `/opt/java-test/target/app.jar` 复制到镜像里的 `/app/app.jar`。
- `USER 10001` 让 Java 以非 root 身份运行。服务器上不用创建这个用户。
- `EXPOSE 8080` 只声明端口，实际的端口映射由下面的 `ports` 配置。

**compose.yml** 告诉 Docker 去哪里构建镜像、怎样启动容器。

```yaml
services:
  app:
    build: .
    ports:
      - "${HOST_PORT:-8080}:8080"
    restart: unless-stopped
```

- `build: .` 表示在 `compose.yml` 所在目录找 Dockerfile 并构建镜像。
- `ports` 左边是服务器端口，右边是容器端口。默认是 `8080:8080`，改成 `9000:8080` 后就用服务器的 9000 端口访问。

#### 3. 怎么启动和验证？

在服务器上执行以下命令。`--build` 表示启动前先构建镜像，`-d` 表示后台运行。

```bash
cd /opt/java-test
docker compose up -d --build
```

等应用启动后，执行 `curl http://localhost:8080/hello`，返回 `Hello, Spring Boot!` 就说明发布成功。

**以后只改了 Java 代码**，本地重新打包，上传并覆盖 `target/app.jar`，再执行上面的启动命令。只重启容器仍会运行旧镜像里的 JAR。


### 实操解释

> ⭐️**docker compose up -d --build 执行后就会先执行dockerfile然后再执行compose.yml吗？**
>
> 
>
> 顺序稍微有点不同，**Docker 会先读取 compose.yml，再根据里面的配置决定是否使用 Dockerfile 构建镜像。**
>
> 当你执行：
>
> ```bash
> docker compose up -d --build
> ```
>
> 执行流程如下：
>
> ```text
> 读取 compose.yml
>        ↓
> 发现 build: .
>        ↓
> 读取 Dockerfile
>        ↓
> 构建 Docker 镜像
>        ↓
> 根据 compose.yml 中的配置创建容器
>        ↓
> 配置端口映射、重启策略等
>        ↓
> 启动容器，运行 Spring Boot
> ```
>
> 你可以简单理解为：
>
> - **compose.yml** 负责统筹整个部署流程。
> - **Dockerfile** 负责构建镜像。
>
> 所以整个过程中，**Compose 是总指挥，Dockerfile 负责其中的镜像构建环节。**



> ⭐️**为什么/app是工作目录，难道`/opt/java-test`就不是工作目录吗？**
>
> 是我刚才没有讲清楚。我们先把事情想简单一点。
>
> **你始终在服务器的 `/opt/java-test` 目录下操作，根本不需要进入 `/app` 目录。**
>
> 假设你在服务器上执行：
>
> ```bash
> cd /opt/java-test
> docker compose up -d --build
> ```
>
> 这时候 Docker 开始读取你写的 Dockerfile：
>
> ```dockerfile
> FROM eclipse-temurin:21-jre
> WORKDIR /app
> COPY target/app.jar app.jar
> ENTRYPOINT ["java", "-jar", "app.jar"]
> ```
>
> Docker 会按照以下步骤执行：
>
> 1. `FROM`：准备一个包含 Java 21 的运行环境。
> 2. `WORKDIR /app`：在这个环境**内部**创建并进入 `/app` 目录。
> 3. `COPY`：把你服务器上的 JAR 包复制到这个环境内部的 `/app` 目录。
> 4. `ENTRYPOINT`：指定容器启动时，在内部的 `/app` 目录下执行 `java -jar app.jar`。
>
> 整个过程如下：
>
> ```text
> 服务器                              Docker 容器内部
> ┌──────────────────────┐           ┌──────────────────────┐
> │ /opt/java-test/      │           │ /app/                │
> │ ├── Dockerfile       │           │                      │
> │ ├── compose.yml      │           │                      │
> │ └── target/          │   COPY    │                      │
> │     └── app.jar ─────┼──────────►│ └── app.jar          │
> │                      │           │                      │
> │ 你在这里执行命令       │           │ Java 程序在这里运行    │
> └──────────────────────┘           └──────────────────────┘
> ```
>
> **你只需要记住一句话：`/opt/java-test` 是你操作的地方，`/app` 是 Java 程序运行的地方。**
>
> `WORKDIR /app` 不会改变你在服务器上所在的目录，也不需要你手动在服务器上创建 `/app`。



> ⭐️**你这次回答的不错，然后你再把**
>
> ```dockerfile
> USER 10001
> EXPOSE 8080
> ```
>
> **加上，告诉我这又是什么意思？**
>
> 
>
> 好，我们把这两行加回来，看看完整的 Dockerfile。
>
> ```dockerfile
> FROM eclipse-temurin:21-jre
> 
> WORKDIR /app
> 
> COPY target/app.jar app.jar
> 
> USER 10001
> 
> EXPOSE 8080
> 
> ENTRYPOINT ["java", "-jar", "app.jar"]
> ```
>
> 我们继续按照刚才的思路理解。
>
>
> 📚**一、USER 10001 是什么意思？**
>
> ```dockerfile
> USER 10001
> ```
>
> 意思是**让容器内部的 Java 程序以用户 ID 为 10001 的身份运行。**
>
> 你平时登录 Linux 服务器，可能使用的是 `root` 用户，拥有很高的权限。
>
> Docker 容器内部同样存在用户和权限的概念。
>
> 如果不指定 `USER`，我们使用的这个基础镜像默认会以 root 身份运行程序。
>
> 为了安全，我们指定一个普通的、非 root 用户来运行 Java 程序。
>
> ```text
> 服务器
> ┌─────────────────────────────┐
> │ 用户：root                   │
> │                             │
> │   Docker 容器                │
> │   ┌───────────────────────┐ │
> │   │ 用户ID：10001          │ │
> │   │                       │ │
> │   │ java -jar app.jar     │ │
> │   └───────────────────────┘ │
> └─────────────────────────────┘
> ```
>
> 你可能会有几个疑问。
>
> - **为什么是 10001？** 这是我们自己选取的非 root 用户 ID，没有特殊含义。
> - **需要我在服务器上创建这个用户吗？** 不需要。
> - **这行可以不写吗？** 可以，但生产环境建议保留。
>
> 
>
> 📚**二、EXPOSE 8080 是什么意思？**
>
> ```dockerfile
> EXPOSE 8080
> ```
>
> 意思是**声明这个容器内的应用使用 8080 端口提供服务。**
>
> 我们知道，Spring Boot 默认运行在 8080 端口。
>
> 但是现在 Spring Boot 运行在 Docker 容器内部，所以这个 8080 是容器内部的端口。
>
> ```text
> 服务器
> ┌──────────────────────────────┐
> │                              │
> │   Docker 容器                 │
> │   ┌────────────────────────┐ │
> │   │                        │ │
> │   │  Spring Boot           │ │
> │   │  监听端口：8080          │ │
> │   │                        │ │
> │   └────────────────────────┘ │
> └──────────────────────────────┘
> ```
>
> **这里有一个非常重要的知识点，EXPOSE 只是声明端口，并不会自动将端口开放给外部访问，也不会设置 Spring Boot 的监听端口。**
>
> 真正负责端口映射的是 compose.yml 中的配置。
>
> ```yaml
> ports:
>   - "8080:8080"
> ```
>
> 左边是服务器端口，右边是容器端口。
>
> ```text
> 浏览器访问
> http://服务器IP:8080
>           │
>           ▼
> ┌──────────────────────────────┐
> │ 服务器端口 8080               │
> │          │                   │
> │          │ 端口映射           │
> │          ▼                   │
> │   ┌──────────────────────┐   │
> │   │ 容器端口 8080         │   │
> │   │          │           │   │
> │   │          ▼           │   │
> │   │ Spring Boot          │   │
> │   └──────────────────────┘   │
> └──────────────────────────────┘
> ```
>
> 假设你把 compose.yml 改成：
>
> ```yaml
> ports:
>   - "9000:8080"
> ```
>
> 那么你就需要通过下面的地址访问。
>
> ```text
> http://服务器IP:9000/hello
> ```
>
> 而容器内部的 Spring Boot 依然运行在 8080 端口。
>
> 
>
> 📚**三、现在重新理解整个 Dockerfile**
>
> ```dockerfile
> # 1. 准备一个包含 Java 21 的运行环境
> FROM eclipse-temurin:21-jre
> 
> # 2. 在这个环境内部创建并进入 /app 目录
> WORKDIR /app
> 
> # 3. 将服务器上的 JAR 包复制到内部的 /app 目录
> COPY target/app.jar app.jar
> 
> # 4. 指定使用非 root 用户运行程序
> USER 10001
> 
> # 5. 声明应用使用容器内部的 8080 端口
> EXPOSE 8080
> 
> # 6. 容器启动时执行 Java 程序
> ENTRYPOINT ["java", "-jar", "app.jar"]
> ```
>
> **你可以把整个 Dockerfile 理解为一份给 Docker 的说明书，告诉它：**
>
> > 帮我准备一个 Java 21 的运行环境，在里面创建一个 `/app` 目录，把我的 JAR 包放进去，使用普通用户运行，应用使用 8080 端口，每次容器启动时就执行 `java -jar app.jar`。



## 发新包如何操作？

> ⭐️**我每次新发包的时候需要手动去删除旧的容器和镜像吗？还是说直接重新打包放到/java-test/target，然后在/java-test去执行docker compose up -d --build即可？**
>
> **直接按照你说的第二种方式操作即可，不需要手动删除旧容器和旧镜像。**
>
> ## 每次重新发布只需要三步
>
> 1. 本地重新打包，执行 `mvn clean package`。
> 2. 上传新的 `app.jar`，覆盖服务器上的 `/opt/java-test/target/app.jar`。
> 3. 在服务器上执行：
>
> ```bash
> cd /opt/java-test
> docker compose up -d --build
> ```
>
> ## Docker 会自动做什么？
>
> ```text
> 读取 compose.yml
>        ↓
> 根据 Dockerfile 重新构建镜像
>        ↓
> 检测到镜像发生变化
>        ↓
> 自动停止旧容器
>        ↓
> 自动替换旧容器
>        ↓
> 使用新镜像启动新容器
> ```
>
> ## 那旧容器和旧镜像怎么办？
>
> | 对象   | 是否自动处理             |
> | ------ | ------------------------ |
> | 旧容器 | ✅ 自动停止并替换         |
> | 新镜像 | ✅ 自动构建               |
> | 新容器 | ✅ 自动创建并启动         |
> | 旧镜像 | ❌ 可能残留，占用磁盘空间 |
>
> 旧镜像可以定期清理，无须每次发布都清理。
>
> ```bash
> # 查看所有镜像
> docker images
> 
> # 清理没有标签且没有容器引用的悬空镜像
> docker image prune
> ```
>
> 参考 [Docker Compose 官方文档](https://docs.docker.com/reference/cli/docker/compose/up/)。
>
> **所以以后每次发版，记住一句话：重新打包 → 覆盖 JAR → 执行 `docker compose up -d --build`。**
>
> 不需要提前执行 `docker compose down`。



> ⭐️**备份的话就是在target下复制旧包备份一下即可，对吗？**
>
> 对的，**按照你目前的部署方式，直接在 `target` 目录下备份旧 JAR 包即可。**
>
> ## 1. 发布前备份
>
> ```bash
> cd /opt/java-test/target
> cp app.jar app.jar.bak
> ```
>
> ## 2. 上传新包
>
> 上传新的 `app.jar`，覆盖原来的文件。
>
> ```text
> /opt/java-test/
> ├── Dockerfile
> ├── compose.yml
> └── target/
>     ├── app.jar       ← 新版本
>     └── app.jar.bak   ← 旧版本
> ```
>
> ## 3. 重新发布
>
> ```bash
> cd /opt/java-test
> docker compose up -d --build
> ```
>
> ## 4. 如果新版本有问题，回滚
>
> ```bash
> cd /opt/java-test
> cp target/app.jar.bak target/app.jar
> docker compose up -d --build
> ```
>
> 这样就恢复到之前的版本了。
>
> **建议备份时带上时间戳**，避免多次发布覆盖之前的备份。
>
> ```bash
> cp app.jar app-$(date +%Y%m%d-%H%M%S).jar
> ```
>
> 例如：
>
> ```text
> target/
> ├── app.jar
> ├── app-20261213-143000.jar
> └── app-20261213-160000.jar
> ```
>
> 由于你的 Dockerfile 明确指定了 `COPY target/app.jar app.jar`，所以这些备份包不会被复制到镜像中。







# python项目打包发布流程

## 流程总结

**Docker 部署流程**

1. **准备项目**：编写 `Dockerfile`、`compose.yml` 和 `.dockerignore`，准备依赖配置文件。
2. **打包项目**：将源码和部署配置打包成 ZIP，排除 `.env`、`.venv`、`.git`、`dist` 等目录和文件。
3. **上传项目**：将 ZIP 上传至已安装 Docker 和 Docker Compose 的服务器。
4. **解压项目**：执行 `unzip 项目名.zip`，进入项目目录。
5. **配置环境变量**：执行 `cp .env.example .env`，填写模型地址、模型名称和 API Key，设置 `USE_MOCK=0`。
6. **构建并启动容器**：执行 `docker compose up -d --build`。
7. **检查运行状态**：执行 `docker compose ps` 查看容器状态，执行 `docker compose logs -f` 查看日志。
8. **验证接口**：访问 `http://127.0.0.1:8000/api/info`，检查 MCP、Skill 和模型是否加载成功。
9. **访问项目**：通过 SSH 端口转发或反向代理访问 Web 页面。
10. **后续更新**：重新打包、上传、解压，保留服务器上的 `.env`，再次执行 `docker compose up -d --build`。



# 有了镜像还需要nginx吗？

> ⭐️**compose.yml配置后就是通过ip加端口直接访问了，那还要nginx干嘛？**
>
> 
>
> **你理解得没错，Docker Compose 已经可以让外部通过 IP + 端口直接访问应用，完全可以不使用 Nginx。**
>
> 那为什么很多生产环境还要使用 Nginx？我们结合你当前的项目来看。
>
> 📚**一、你现在的部署方式**
>
> 你的 `compose.yml`：
>
> ```yaml
> services:
>   app:
>     build: .
>     ports:
>       - "${HOST_PORT:-8080}:8080"
>     restart: unless-stopped
> ```
>
> 访问流程如下：
>
> ```text
> 用户浏览器
>     │
>     │ http://公网IP:8080/hello
>     ▼
> 阿里云服务器（8080端口）
>     │
>     │ Docker 端口映射
>     ▼
> Spring Boot 容器（8080端口）
>     │
>     ▼
> Hello, Spring Boot!
> ```
>
> 这种方式非常适合你现在学习 Docker 和测试项目。
>
> 📚**二、增加 Nginx 后的部署方式**
>
> ```text
> 用户浏览器
>     │
>     │ https://www.example.com/hello
>     ▼
> Nginx（80/443端口）
>     │
>     │ 反向代理
>     ▼
> Spring Boot 容器（8080端口）
>     │
>     ▼
> Hello, Spring Boot!
> ```
>
> 用户只需要访问 Nginx，由 Nginx 决定将请求转发到哪个服务。
>
> 📚**三、Nginx 到底有什么用？**
>
> 📚**1. 统一管理多个项目**
>
> 假设以后你的服务器部署了三个项目。
>
> 没有 Nginx：
>
> | 项目     | 访问地址             |
> | -------- | -------------------- |
> | 用户系统 | `http://公网IP:8080` |
> | 订单系统 | `http://公网IP:8081` |
> | 管理系统 | `http://公网IP:8082` |
>
> 使用 Nginx 后：
>
> | 项目     | 访问地址                    | 内部转发 |
> | -------- | --------------------------- | -------- |
> | 用户系统 | `https://user.example.com`  | 8080     |
> | 订单系统 | `https://order.example.com` | 8081     |
> | 管理系统 | `https://admin.example.com` | 8082     |
>
> 多个项目可以共用 443 端口，Nginx 根据域名进行转发。
>
> 📚**2. 前后端分离部署**
>
> 这是实际开发中非常常见的场景。
>
> 假设你以后使用 Vue + Spring Boot：
>
> ```text
>                  用户浏览器
>                      │
>             https://example.com
>                      │
>                    Nginx
>                   /     \
>                  /       \
>                 ▼         ▼
>            静态资源      /api/*
>            Vue 前端        │
>            HTML、JS        ▼
>            CSS、图片    Spring Boot
>                         :8080
> ```
>
> | 请求地址           | 处理方式           |
> | ------------------ | ------------------ |
> | `/`                | 返回 Vue 首页      |
> | `/assets/index.js` | 返回 JS 文件       |
> | `/api/hello`       | 转发给 Spring Boot |
> | `/api/login`       | 转发给 Spring Boot |
>
> 前后端可以使用同一个域名，也能避免常见的浏览器跨域问题。
>
> 📚**3. 集中管理 HTTPS 证书**
>
> Nginx 可以统一配置 SSL/TLS 证书。
>
> ```text
> 浏览器 ── HTTPS ──▶ Nginx ── HTTP ──▶ Spring Boot
> ```
>
> 后端项目可以继续使用 HTTP，由 Nginx 统一处理 HTTPS 连接。
>
> 📚**4. 负载均衡**
>
> 假设你的 Spring Boot 项目访问量越来越大，需要启动三个应用实例。
>
> ```text
>                  用户请求
>                     │
>                   Nginx
>                 /   │   \
>                ▼    ▼    ▼
>              App1  App2  App3
>              8080  8081  8082
> ```
>
> Nginx 可以将请求分配到不同的应用实例。
>
> 📚**5. 其他功能**
>
> - 请求限流
> - 访问控制
> - 静态资源缓存
> - Gzip 压缩
> - 统一访问日志
> - 隐藏后端服务端口
>
> 📚**四、Docker Compose 和 Nginx 的区别**
>
> | 功能                   | Docker Compose | Nginx |
> | ---------------------- | -------------- | ----- |
> | 管理容器生命周期       | ✅              | ❌     |
> | 编排多个容器           | ✅              | ❌     |
> | 宿主机端口映射         | ✅              | ❌     |
> | HTTP 反向代理          | ❌              | ✅     |
> | 根据域名和路径分发请求 | ❌              | ✅     |
> | HTTPS 证书管理         | ❌              | ✅     |
> | HTTP 负载均衡          | ❌              | ✅     |
> | 静态资源服务           | ❌              | ✅     |
>
> 两者可以配合使用，甚至 Nginx 自己也可以作为一个容器，通过 Compose 统一管理。
>
> 📚**五、以后推荐你的部署架构**
>
> ```text
>               阿里云 ECS（Ubuntu 24.04）
> ┌─────────────────────────────────────────┐
> │                                         │
> │          Docker Compose                 │
> │   ┌─────────────────────────────────┐   │
> │   │       Nginx 容器                 │   │
> │   │       对外开放 80、443            │   │
> │   └───────────────┬─────────────────┘   │
> │                   │                     │
> │          Docker 内部网络                 │
> │                   │                     │
> │   ┌───────────────▼─────────────────┐   │
> │   │       Spring Boot 容器           │   │
> │   │       Dragonwell JDK 21         │   │
> │   │       内部端口 8080              │   │
> │   └───────────────┬─────────────────┘   │
> │                   │                     │
> │          ┌────────┴────────┐            │
> │          ▼                 ▼            │
> │      MySQL 容器         Redis 容器       │
> │        3306               6379          │
> │                                         │
> └─────────────────────────────────────────┘
> ```
>
> 这样业务访问只需要对外开放 80、443，Spring Boot、MySQL 和 Redis 都可以通过 Docker 内部网络通信，无需将它们的端口发布到公网。
>
> **对于你目前的 Java 测试项目，暂时不需要 Nginx。** 等你开始部署 Vue 前端、配置域名、HTTPS 或多个后端服务时，再引入 Nginx，就能更直观地体会它的作用了。



> **⭐️启动nginx就可以对整个服务器的所有端口以及路径进行监听吗？**
>
> **不能。Nginx 只能监听你在配置文件中指定的端口，并处理发送到这些端口的请求。**
>
> 需要区分两个概念：**端口监听（listen）** 和 **路径匹配（location）**。
>
> 📚**一、Nginx 如何监听端口？**
>
> 假设你的服务器运行了以下服务：
>
> | 服务        | 端口    |
> | ----------- | ------- |
> | Nginx       | 80、443 |
> | Spring Boot | 8080    |
> | MySQL       | 3306    |
> | Redis       | 6379    |
> | SSH         | 22      |
>
> 即使启动了 Nginx，其他服务仍然独立运行。
>
> ```text
> 公网请求
>    │
>    ├── :80    ──────▶ Nginx
>    ├── :443   ──────▶ Nginx
>    ├── :8080  ──────▶ Spring Boot
>    ├── :3306  ──────▶ MySQL
>    ├── :6379  ──────▶ Redis
>    └── :22    ──────▶ SSH
> ```
>
> 假设这些端口都允许外部访问，那么访问 `http://公网IP:8080/hello` 就会直接到达 Spring Boot，完全绕过 Nginx。
>
> 📚**二、Nginx 如何监听路径？**
>
> 假设 Nginx 安装在 Ubuntu 宿主机上，配置如下：
>
> ```nginx
> server {
>     listen 80;
>     server_name _;
> 
>     location / {
>         root /var/www/html;
>         index index.html;
>     }
> 
>     location /api/ {
>         proxy_pass http://127.0.0.1:8080/;
>     }
> 
>     location /admin/ {
>         proxy_pass http://127.0.0.1:8081/;
>     }
> }
> ```
>
> 此时访问效果如下：
>
> | 用户访问地址                | Nginx 处理方式           |
> | --------------------------- | ------------------------ |
> | `http://公网IP/`            | 返回静态首页             |
> | `http://公网IP/api/hello`   | 转发到 `8080/hello`      |
> | `http://公网IP/api/user`    | 转发到 `8080/user`       |
> | `http://公网IP/admin/login` | 转发到 `8081/login`      |
> | `http://公网IP:8080/hello`  | 绕过 Nginx，直接访问后端 |
>
> 因为 HTTP 默认端口是 80，所以访问时可以省略 `:80`。
>
> **只有先到达 Nginx 所监听端口的 HTTP 请求，才会进行路径匹配。**
>
> 📚**三、Nginx 能不能同时监听多个端口？**
>
> 可以。
>
> ```nginx
> server {
>     listen 80;
>     listen 8000;
>     listen 9000;
> 
>     location / {
>         proxy_pass http://127.0.0.1:8080;
>     }
> }
> ```
>
> 此时访问以下三个地址都会转发到 Spring Boot：
>
> ```text
> http://公网IP/hello
> http://公网IP:8000/hello
> http://公网IP:9000/hello
> ```
>
> 但是，如果你的 Docker 已经占用了宿主机的 `0.0.0.0:8080`，Nginx 再尝试监听相同的地址和端口，通常会报端口冲突。
>
> 📚**四、如何让所有 Web 请求都经过 Nginx？**
>
> 这就涉及你当前的 `compose.yml` 了。
>
> 你目前的配置：
>
> ```yaml
> ports:
>   - "8080:8080"
> ```
>
> 如果 Nginx 安装在宿主机上，可以改成：
>
> ```yaml
> ports:
>   - "127.0.0.1:8080:8080"
> ```
>
> 两者区别：
>
> | 配置                  | 监听范围                   |
> | --------------------- | -------------------------- |
> | `8080:8080`           | 默认绑定宿主机所有网络接口 |
> | `127.0.0.1:8080:8080` | 仅绑定宿主机本地回环地址   |
>
> 然后由 Nginx 统一转发：
>
> ```text
>                 公网用户
>                    │
>                    ▼
>             Nginx（80、443）
>                    │
>                    ▼
>             127.0.0.1:8080
>                    │
>                    ▼
>             Spring Boot 容器
> ```
>
> 如果 Nginx 也部署在 Docker 容器中，则可以直接通过 Docker 内部网络访问 `http://app:8080`，Spring Boot 甚至不需要配置 `ports`。
>
> 📚**五、如何查看服务器到底监听了哪些端口？**
>
> 在你的 Ubuntu 服务器执行：
>
> ```bash
> sudo ss -lntp
> ```
>
> 查看 Docker 容器的端口映射：
>
> ```bash
> docker ps
> ```
>
> **总结一句话：Linux 负责根据端口将连接交给对应的服务，Nginx 收到请求后，再根据域名和 URL 路径决定将请求交给谁处理。**



> **⭐️Nginx只能只能指定端口么？就是整个服务器上的所有端口都可以去指定监听么？**
>
> **可以，Nginx 可以指定监听服务器上几乎任意端口，也可以同时监听多个端口，甚至一段连续的端口。**
>
> 但前提是端口没有被其他服务占用，并且 Nginx 有相应的绑定权限。
>
> 📚**1. 监听单个端口**
>
> ```nginx
> server {
>     listen 8080;
> }
> ```
>
> 📚**2. 同时监听多个端口**
>
> ```nginx
> server {
>     listen 80;
>     listen 8080;
>     listen 8081;
>     listen 9000;
> }
> ```
>
> 📚**3. 监听连续的端口范围**
>
> Nginx 从 1.15.10 版本开始支持端口范围。
>
> ```nginx
> server {
>     listen 8000-8100;
> }
> ```
>
> 这样可以同时监听 8000 到 8100，共 101 个端口。
>
> [官方版本更新记录](https://nginx.org/en/CHANGES)
>
> 📚**4. 那能不能监听整个服务器的 1～65535 端口？**
>
> 理论上可以指定这个范围，但实际部署中基本不可行。
>
> 因为服务器已经有其他服务占用了部分端口：
>
> | 端口 | 已有服务                  | Nginx 能否同时监听相同地址和 TCP 端口 |
> | ---- | ------------------------- | ------------------------------------- |
> | 22   | SSH                       | ❌                                     |
> | 80   | 空闲                      | ✅                                     |
> | 443  | 空闲                      | ✅                                     |
> | 3306 | MySQL                     | ❌                                     |
> | 6379 | Redis                     | ❌                                     |
> | 8080 | Docker 映射的 Spring Boot | ❌                                     |
> | 9000 | 空闲                      | ✅                                     |
>
> 而且监听大量端口还会消耗文件描述符等系统资源。
>
> 📚**5. 最重要的是理解“监听”和“转发”的区别**
>
> 假设你的服务器有三个后端服务：
>
> ```text
> 用户服务：8080
> 订单服务：8081
> 支付服务：8082
> ```
>
> **Nginx 完全不需要监听这三个端口，也可以将请求转发给它们。**
>
> ```nginx
> server {
>     listen 80;
> 
>     location /user/ {
>         proxy_pass http://127.0.0.1:8080/;
>     }
> 
>     location /order/ {
>         proxy_pass http://127.0.0.1:8081/;
>     }
> 
>     location /pay/ {
>         proxy_pass http://127.0.0.1:8082/;
>     }
> }
> ```
>
> 请求流程：
>
> ```text
>                  外部用户
>                     │
>                     ▼
>               Nginx :80
>                     │
>           ┌─────────┼─────────┐
>           │         │         │
>         /user/   /order/    /pay/
>           │         │         │
>           ▼         ▼         ▼
>         8080      8081      8082
>        用户服务   订单服务   支付服务
> ```
>
> 这里 Nginx 只监听了一个端口，却管理了三个后端服务的 HTTP 请求入口。
>
> **记住这两个配置的区别：**
>
> - `listen`：Nginx 在哪个端口接收请求。
> - `proxy_pass`：Nginx 将收到的请求转发到哪个地址和端口。
>
> 通常生产环境中，即使服务器上部署了几十个 Web 服务，Nginx 也只需要对外监听 80 和 443 两个端口。

# 完成投票应用程序（OkHttp 版）

> 目标：
>
> 掌握 App 客户端与服务器端的数据传递，了解应用程序与服务器通讯的基本原理，并使用 OkHttp 实现异步网络请求。

> 说明：本实验使用 **OkHttp 4.12.0** 实现网络请求：点击按钮向服务器提交投票参数，并用 Toast 显示服务器返回结果。

---

### 第一步：准备好服务器端

完成一个完整的服务器端应用，可以通过 Java、Go、Python、Node.js 等实现，并测试可以正常运行；自行约定与服务器的数据交换方式，可以是 JSON、text 等。

> 可下载并解压示例程序 [vote.war](https://github.com/zhouf/vote/releases/download/v1.01/vote_v101.zip) 并部署运行。
>
> 此处假设已准备好服务器，且服务器地址为：`http://192.168.1.102:8080/`
>
> 接收数据输入接口为：`http://192.168.1.102:8080/vote/GetVote`

接口约定：客户端以 POST 方式提交表单参数 `r`，取值为 `1`（赞成）、`2`（反对）、`3`（弃权），服务器返回投票结果文本。

可以在其它电脑上选用接口测试工具（如 PostMan）测试接口是否正常工作：请求地址填写 `http://192.168.1.102:8080/vote/GetVote`，选择 POST，表单（x-www-form-urlencoded）中添加 `r=1`，确认能收到响应后，再开始手机端的程序。

---

### 第二步：创建工程并添加 OkHttp 依赖

创建一个新的 Android 工程（Empty Views Activity 即可），语言选择 Java。

打开 `app/build.gradle.kts`，在 `dependencies { }` 中添加 OkHttp 依赖：

```kotlin
dependencies {
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
}
```

> 如果工程使用的是 Groovy 写法的 `app/build.gradle`，则添加：
> ```groovy
> implementation 'com.squareup.okhttp3:okhttp:4.12.0'
> ```

点击右上角的 **Sync Now**，等待依赖下载完成。

> OkHttp 是 Android 平台主流的网络请求库，内部自动管理连接池和请求线程池，支持异步调用、超时设置、拦截器等。

---

### 第三步：完成手机端页面

在布局文件 `res/layout/activity_main.xml` 中放置三个按钮：赞成、反对、弃权，布局如下（使用 ConstraintLayout）：

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="在线投票"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <Button
        android:id="@+id/button2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="128dp"
        android:onClick="btnClick"
        android:text="反对"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toStartOf="@+id/button3"
        app:layout_constraintHorizontal_bias="0.5"
        app:layout_constraintStart_toEndOf="@+id/button1" />

    <Button
        android:id="@+id/button1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:onClick="btnClick"
        android:text="赞成"
        app:layout_constraintEnd_toStartOf="@+id/button2"
        app:layout_constraintHorizontal_bias="0.5"
        app:layout_constraintHorizontal_chainStyle="spread"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="@+id/button2" />

    <Button
        android:id="@+id/button3"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:onClick="btnClick"
        android:text="弃权"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.5"
        app:layout_constraintStart_toEndOf="@+id/button2"
        app:layout_constraintTop_toTopOf="@+id/button2" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

布局说明：

- 根布局为 `ConstraintLayout`，`@+id/main` 与 `tools:context` 由新项目模板提供；Activity 中的 `ViewCompat.setOnApplyWindowInsetsListener(...)` 也是模板代码，用于处理系统栏边距，保持默认即可。
- 三个按钮都设置了 `android:onClick="btnClick"`，共用一个点击处理方法，而不是各自绑定不同的监听器。
- 按钮文本直接写在布局中，无需再添加字符串资源。

按钮与投票参数的对应关系：

| 按钮 id | 显示文本 | 提交参数 |
| --- | --- | --- |
| `button1` | 赞成 | `r=1` |
| `button2` | 反对 | `r=2` |
| `button3` | 弃权 | `r=3` |

---

### 第四步：使用 OkHttp 实现异步投票请求

打开 `MainActivity.java`，完整代码如下：

```java
public class MainActivity extends AppCompatActivity {

    // 全局 OkHttpClient，复用不要反复 new
    private final OkHttpClient client = new OkHttpClient();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            var systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });
    }

    public void btnClick(View btn) {
        StringBuilder sb = new StringBuilder("r=");
        if (btn.getId() == R.id.button1) {
            sb.append("1");
        } else if (btn.getId() == R.id.button2) {
            sb.append("2");
        } else if (btn.getId() == R.id.button3) {
            sb.append("3");
        } else {
            return;
        }
        String param = sb.toString();

        // 表单类型的请求体
        RequestBody formBody = RequestBody.create(
                param,
                MediaType.parse("application/x-www-form-urlencoded")
        );

        Request request = new Request.Builder()
                .url("http://192.168.1.102:8080/vote/GetVote")
                .post(formBody)
                .build();

        client.newCall(request).enqueue(new Callback() {
            @Override
            public void onFailure(Call call, IOException e) {
                // 请求失败（网络不通、服务器连不上）
                runOnUiThread(() -> Toast.makeText(MainActivity.this,
                        "请求失败：" + e.getMessage(), Toast.LENGTH_SHORT).show());
            }

            @Override
            public void onResponse(Call call, Response response) throws IOException {
                if (response.isSuccessful() && response.body() != null) {
                    String respText = response.body().string();
                    runOnUiThread(() -> Toast.makeText(MainActivity.this,
                            respText, Toast.LENGTH_SHORT).show());
                } else {
                    runOnUiThread(() -> Toast.makeText(MainActivity.this,
                            "服务器返回异常", Toast.LENGTH_SHORT).show());
                }
            }
        });
    }
}
```

> 注意把 `url(...)` 中的地址改成第一步中实际配置的服务器地址。

### 代码要点解析

1. **复用 OkHttpClient**：`client` 定义为成员变量，`OkHttpClient` 内部维护连接池和线程池，应当全局复用，不要在每次点击时 `new` 一个。
2. **识别按钮并拼装参数**：`btn.getId()` 判断用户点击了哪个按钮，拼出 `r=1` / `r=2` / `r=3`。
3. **构造请求体**：`RequestBody.create(param, MediaType.parse("application/x-www-form-urlencoded"))` 声明以表单形式提交数据，与服务器端解析方式保持一致。
4. **构造请求**：`Request.Builder().url(...).post(formBody).build()` 指定接口地址和 POST 方法。
5. **发起异步请求**：`client.newCall(request).enqueue(...)` 不会阻塞主线程。`onFailure()` 处理网络异常（如服务器未启动、IP 错误），`onResponse()` 处理服务器响应。
6. **切回主线程更新 UI**：`enqueue` 的回调运行在子线程中，不能直接操作界面，因此用 `runOnUiThread(...)` 切换到主线程后再弹出 Toast。
7. **判断响应结果**：`response.isSuccessful()` 表示 HTTP 状态码为 2xx；`response.body().string()` 读取响应文本（只能调用一次）。更严谨的写法可以用 `try (Response r = response) { ... }` 确保响应被关闭。

---

### 第五步：开启网络访问权限

程序需要访问网络，修改 `AndroidManifest.xml`，在 `<manifest>` 标签内添加网络权限：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

此外，本实验使用 `http://` 明文传输。从 Android 9（API 28）开始，系统默认限制明文 HTTP 请求，若运行时提示 `CLEARTEXT communication ... not permitted`，需在 `<application>` 标签中添加：

```xml
<application
    ...
    android:usesCleartextTraffic="true">
```

> 若服务器使用 HTTPS，则无需添加 `usesCleartextTraffic`。

---

### 第六步：测试运行与常见问题

1. 确认手机/模拟器与服务器处于同一个局域网，服务器已启动，并已按实际 IP 修改代码中的 URL。
2. 先在电脑浏览器或 PostMan 中访问接口，确认服务器工作正常。
3. 运行 App，点击“赞成 / 反对 / 弃权”按钮，屏幕下方应以 Toast 形式显示服务器返回的投票结果。

> 注意不要使用 `localhost` 或 `127.0.0.1`：在模拟器上这指向模拟器自身，而不是电脑。同时注意电脑端防火墙是否拦截了 8080 端口。

常见问题排查：

| 现象 | 可能原因与解决办法 |
| --- | --- |
| Toast 显示“请求失败：...” | 服务器未启动、IP 写错、手机与服务器不在同一网络、防火墙拦截端口 |
| 提示 `CLEARTEXT communication not permitted` | 未添加 `android:usesCleartextTraffic="true"` |
| Toast 显示“服务器返回异常” | 接口路径错误或服务器返回非 2xx，检查 `/vote/GetVote` 与请求方法 |
| 服务器收不到 `r` 参数 | 检查请求体是否为 `application/x-www-form-urlencoded`，参数名是否为 `r` |
| 点击按钮无反应 | 检查按钮的 `android:onClick` 是否与 Java 方法名 `btnClick` 完全一致 |

### 实验小结

通过本实验，可以掌握：

- 在 Android 工程中引入第三方库（OkHttp）的方法；
- 使用 `RequestBody` / `Request` 构造 POST 表单请求；
- 使用 `enqueue()` 发起异步网络请求，并在回调中切换回主线程更新 UI；
- 客户端与服务器通过 HTTP 传递数据的完整流程。

**思考题**：

1. 如果需要在界面上显示当前各选项的票数，应该如何解析服务器返回的数据并更新 TextView？
2. 如果要给请求设置连接超时和读取超时，如何使用 `new OkHttpClient.Builder()` 进行配置？
3. 为什么在 `enqueue()` 的回调中不能直接更新界面，而需要使用 `runOnUiThread()`？

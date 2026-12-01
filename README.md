# HackMD.API

[![Build status](https://dev.azure.com/twDevOpsLabs/HackMD.API/_apis/build/status/HackMD.API-ASP.NET%20Core-CI)](https://dev.azure.com/twDevOpsLabs/HackMD.API/_build/latest?definitionId=103)
[![NuGet](https://img.shields.io/nuget/v/HackMD.API)](https://www.nuget.org/packages/HackMD.API)

## English

HackMD.API is a C# client library for the [HackMD API](https://hackmd.io/@hackmd-api). It supports .NET Core 3.1 and later.

### Installation

```shell
dotnet add package HackMD.API
```

### Authentication

Create an API token in HackMD by following the [official instructions](https://hackmd.io/@hackmd-api/how-to-issue-an-api-token), then pass it to `HackMDClient`:

```csharp
using HackMD.API;

var client = new HackMDClient("YOUR_HACKMD_API_TOKEN");
```

Keep your token secret. Avoid committing it to source control; use a secure configuration provider such as environment variables or a secret store.

### Examples

Create and retrieve a note:

```csharp
var created = client.CreateNote(new Note
{
    title = "My note",
    content = "Hello, HackMD!",
    commentPermission = CommentPermissionPermission.disabled,
    readPermission = ReadWritePermission.owner,
    writePermission = ReadWritePermission.owner
});

var note = client.GetNote(created.id);
Console.WriteLine(note.content);
```

The client also provides `UpdateNote`, `DeleteNote`, and `GetUserInformation`. These API methods are synchronous.

## 繁體中文

HackMD.API 是用於呼叫 [HackMD API](https://hackmd.io/@hackmd-api) 的 C# 用戶端程式庫，支援 .NET Core 3.1 及更新版本。

### 安裝

```shell
dotnet add package HackMD.API
```

### 驗證

請依照 [HackMD 官方說明](https://hackmd.io/@hackmd-api/how-to-issue-an-api-token)建立 API Token，並傳入 `HackMDClient`：

```csharp
using HackMD.API;

var client = new HackMDClient("YOUR_HACKMD_API_TOKEN");
```

請妥善保管 Token，避免將其提交至原始碼版本控制；建議使用環境變數或秘密管理服務等安全設定方式。

### 範例

建立並取得文件：

```csharp
var created = client.CreateNote(new Note
{
    title = "我的文件",
    content = "你好，HackMD！",
    commentPermission = CommentPermissionPermission.disabled,
    readPermission = ReadWritePermission.owner,
    writePermission = ReadWritePermission.owner
});

var note = client.GetNote(created.id);
Console.WriteLine(note.content);
```

用戶端也提供 `UpdateNote`、`DeleteNote` 與 `GetUserInformation` 方法；以上 API 方法皆為同步呼叫。

## License / 授權

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

本專案採用 MIT 授權，詳情請參閱 [LICENSE](LICENSE)。

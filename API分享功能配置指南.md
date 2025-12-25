# API分享链接功能配置指南

为了让API调用分享链接的功能有效，您需要完成以下配置：

## 1. 环境变量配置

首先，您需要在项目根目录创建一个`.env`文件，并配置以下环境变量：

```env
# Cloudflare账户配置
CLOUDFLARE_ACCOUNT_ID=您的Cloudflare账户ID

# Cloudflare R2存储配置
CLOUDFLARE_R2_ACCESS_KEY_ID=您的R2访问密钥ID
CLOUDFLARE_R2_SECRET_ACCESS_KEY=您的R2秘密访问密钥
R2_PUBLIC_URL=您的R2存储桶的公共访问URL

# Cloudflare KV配置
CLOUDFLARE_KV_NAMESPACE_ID=您的KV命名空间ID
CLOUDFLARE_KV_API_TOKEN=您的KV API令牌

# 其他配置
BUCKET_NAME=christmas-tree-photos
```

### 如何获取这些环境变量：

#### Cloudflare账户ID
1. 登录Cloudflare控制台
2. 点击右上角的账户名称
3. 账户ID将显示在下拉菜单中

#### Cloudflare R2配置
1. 在Cloudflare控制台中，导航到`R2`部分
2. 创建一个新的存储桶（名称：`christmas-tree-photos`）
3. 点击存储桶的设置图标
4. 点击"管理R2 API令牌"
5. 创建一个新的API令牌，选择"编辑"权限
6. 保存访问密钥ID和秘密访问密钥
7. 为存储桶启用公共访问

#### Cloudflare KV配置
1. 在Cloudflare控制台中，导航到`KV`部分
2. 创建一个新的命名空间
3. 保存命名空间ID
4. 创建一个API令牌，授予"KV写入"和"KV读取"权限

## 2. API路由配置

确保以下API文件存在且配置正确：

### api/get-upload-urls.ts
- 生成预签名上传URL
- 配置Cloudflare R2客户端

### api/complete-upload.ts
- 将分享数据存储到Cloudflare KV
- 返回分享链接

### api/share.ts
- 从Cloudflare KV检索分享数据

## 3. Vercel部署配置

确保vercel.json文件包含以下配置：

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "npm install",
  "framework": null,
  "rewrites": [
    {
      "source": "/((?!api).*)",
      "destination": "/index.html"
    }
  ]
}
```

## 4. 前端代码配置

### App.tsx
- 已正确实现分享链接加载逻辑，优先使用API，失败时回退到localStorage

### UIOverlay.tsx
- 已正确实现分享链接生成逻辑，优先使用API，失败时回退到localStorage

## 5. 本地开发

如果您想在本地开发环境中测试API功能，建议使用Vercel CLI：

```bash
# 安装Vercel CLI
npm install -g vercel

# 登录Vercel
vercel login

# 运行本地开发服务器
vercel dev
```

## 6. 部署到Vercel

1. 将项目推送到GitHub/GitLab/Bitbucket
2. 在Vercel控制台中导入项目
3. 在项目设置中添加环境变量（与.env文件中的相同）
4. 部署项目

## 7. 验证功能

部署完成后，您可以：
1. 上传照片
2. 点击"生成分享链接"
3. 复制分享链接
4. 在新窗口中打开分享链接，验证照片是否正确加载

## 注意事项

- 如果API功能无法正常工作，系统会自动回退到localStorage方案（仅在同一浏览器中有效）
- 确保所有环境变量都正确配置
- 确保Cloudflare R2存储桶和KV命名空间都已正确设置
- 确保Vercel部署配置正确

如果您遇到任何问题，请检查浏览器控制台和Vercel日志以获取详细错误信息。
# 创建详细的使用说明
@"
# 🚀 Spring Boot 项目模板 - initialspringboot

## 技术栈
- JDK 24
- Spring Boot 3.5.4
- Gradle
- 热部署支持

## 📋 使用说明

### 1. 复制本项目
\`\`\`bash
# 复制模板项目
cp -r initialspringboot my-new-project
cd my-new-project
\`\`\`

### 2. 修改配置
- 修改 \`settings.gradle\`: \`rootProject.name = 'my-new-project'\`
- 修改 \`build.gradle\`: \`group = 'com.yourcompany.myproject'\`
- 修改包名: \`com/gjrcompany/project\` → \`com/yourcompany/myproject\`

### 3. 清理并运行
\`\`\`bash
./gradlew clean
./gradlew bootRun
\`\`\`

## ⚙️ 默认配置
- 端口: 8086
- 上下文路径: /api
- 热部署: 已启用

## 📁 项目结构
\`\`\`
initialspringboot/
├── src/
│   └── main/
│       ├── java/com/gjrcompany/project/
│       │   ├── Application.java
│       │   └── controller/
│       │       └── HelloController.java
│       └── resources/
│           └── application.yml
├── build.gradle
├── settings.gradle
├── gradlew
└── gradlew.bat
\`\`\`

## 🎯 快速开始
访问: http://localhost:8086/api/hello
"@ > TEMPLATE_README.md
# 快速实施指南

这份文档帮助您快速开始改进项目。我们已经为您准备好了所有建议，现在您可以按照这个指南逐步实施。

## 📚 文档导航

我们创建了以下文档，建议按顺序阅读：

1. **REVIEW_SUMMARY.md** （⭐ 从这里开始）
   - 快速了解项目审查结果
   - 查看整体评价和主要建议
   - 约5分钟阅读

2. **CODE_REVIEW.md** 
   - 详细的代码问题分析
   - 包含具体代码示例
   - 约15-20分钟阅读

3. **IMPROVEMENTS.md**
   - 按优先级排序的改进建议
   - 完整的实现代码示例
   - 可作为实施手册使用

4. **PROJECT_STRUCTURE.md**
   - 项目结构和工作流程图
   - 帮助理解代码组织
   - 可作为开发参考

## 🚀 第一周改进计划

### Day 1-2: 高优先级改进

#### 任务1: 改进错误处理（1-2小时）

**位置**: 在 `fetchCourseTableFromUrl` 函数中查找错误处理部分

**当前代码**:
```javascript
if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
}
```

**替换为**:
```javascript
if (!response.ok) {
    let errorMsg = `HTTP错误! 状态码: ${response.status}`;
    if (response.status === 401) {
        errorMsg += '\n\n❌ 未授权访问\n💡 请先登录教务系统';
    } else if (response.status === 404) {
        errorMsg += '\n\n❌ 未找到课程表数据\n💡 请检查学期ID和学生ID是否正确';
    } else if (response.status === 500) {
        errorMsg += '\n\n❌ 服务器错误\n💡 请稍后重试或联系管理员';
    }
    throw new Error(errorMsg);
}
```

#### 任务2: 添加数据验证（1-2小时）

**步骤1**: 在文件中添加新的验证函数（建议放在 `parseCourseTableFromHTML` 函数后）

**添加代码**:
```javascript
// 验证课程数据完整性
function validateCourse(course) {
    const required = ['课程名称', '星期', '开始节数', '结束节数'];
    const missing = required.filter(field => !course[field]);
    
    if (missing.length > 0) {
        console.warn(`⚠️ 课程缺少必要字段: ${missing.join(', ')}`, course);
        return false;
    }
    
    // 验证星期数
    if (typeof course.星期 !== 'number' || course.星期 < 1 || course.星期 > 7) {
        console.warn('⚠️ 无效的星期数:', course.星期, course);
        return false;
    }
    
    // 验证节数
    if (course.开始节数 > course.结束节数) {
        console.warn('⚠️ 开始节数大于结束节数:', course);
        return false;
    }
    
    return true;
}
```

**步骤2**: 修改 `generateCSV` 函数的开始部分

**在函数中找到并替换**:
```javascript
function generateCSV(courses) {
    if (!courses || courses.length === 0) {
        console.warn('⚠️ 没有课程数据可导出');
        return;
    }
    
    // 验证并过滤课程数据
    const validCourses = courses.filter(validateCourse);
    if (validCourses.length < courses.length) {
        const invalid = courses.length - validCourses.length;
        showNotification(`⚠️ 发现 ${invalid} 门课程数据不完整，已自动过滤`, 'error');
    }
    
    if (validCourses.length === 0) {
        showNotification('❌ 没有有效的课程数据', 'error');
        return;
    }
    
    // 使用validCourses替代courses
    console.log(`📝 生成CSV前检查数据: ${validCourses.length} 门有效课程`);
    
    // ... 继续原来的代码，但使用 validCourses
```

#### 任务3: 使用更安全的DOM操作（15分钟）

**位置**: 在 `processAllInOne` 函数中查找创建临时div的代码

**当前代码**:
```javascript
const tempDiv = document.createElement('div');
tempDiv.innerHTML = htmlContent;
const courses = parseCourseTableFromHTML(tempDiv);
```

**替换为**:
```javascript
// 使用DOMParser更安全
const parser = new DOMParser();
const doc = parser.parseFromString(htmlContent, 'text/html');
const courses = parseCourseTableFromHTML(doc);
```

### Day 3-4: 中优先级改进

#### 任务4: 提取公共函数（2-3小时）

**在文件开头添加工具函数**:
```javascript
// 工具函数：查找元素
function findElementBySelectors(selectors) {
    for (let selector of selectors) {
        const element = document.querySelector(selector);
        if (element) {
            console.log(`✓ 找到元素: ${selector}`);
            return element;
        }
    }
    console.log('✗ 未找到元素');
    return null;
}

// 工具函数：文件名清理
function sanitizeFilename(filename) {
    if (!filename || typeof filename !== 'string') {
        return 'course-table';
    }
    return filename.replace(/[^a-zA-Z0-9\u4e00-\u9fa5\-_]/g, '_');
}

// 工具函数：下载文件
function downloadFile(content, filename, mimeType) {
    const blob = new Blob([content], { type: mimeType });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    a.style.display = 'none';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
}
```

**然后更新使用这些函数的地方**:

1. 在 `getCurrentSemester` 中使用 `findElementBySelectors`
2. 在 `fetchCourseTableFromUrl` 中使用 `sanitizeFilename`
3. 在 `generateCSV` 中使用 `downloadFile`

### Day 5-7: 测试和文档

#### 任务5: 测试所有改进（2-3小时）

创建测试清单：

- [ ] 测试正常获取课程表
- [ ] 测试错误处理（未登录状态）
- [ ] 测试数据验证（模拟不完整数据）
- [ ] 测试CSV导出
- [ ] 测试所有按钮功能
- [ ] 测试快捷键
- [ ] 检查控制台是否有错误

#### 任务6: 更新文档（1小时）

更新 `readme.md`：

```markdown
## 更新日志

### v2.1 (开发中)

#### 计划改进
- 🔄 增强错误处理，提供更详细的错误信息和解决建议
- 🔄 添加课程数据验证，自动过滤不完整数据
- 🔄 使用DOMParser替代innerHTML，提升安全性
- 🔄 提取公共函数，提高代码可维护性

### v2.0 (当前版本)
...
```

**注意**: 完成所有改进后，将版本号更新为 v2.1，并更新脚本文件头部的版本号。

## 📋 完整检查清单

在发布新版本前，确保完成以下所有项：

### 代码质量
- [ ] 所有改进都已实施
- [ ] 代码已经测试
- [ ] 没有控制台错误
- [ ] 变量命名清晰
- [ ] 添加了必要的注释

### 功能测试
- [ ] ✅ 一键获取+解析功能正常
- [ ] ✅ 单独获取HTML功能正常
- [ ] ✅ 单独解析CSV功能正常
- [ ] ✅ 调试信息显示正确
- [ ] ✅ 快捷键工作正常
- [ ] ✅ 通知提示显示正确

### 错误处理
- [ ] ✅ 未登录时显示友好提示
- [ ] ✅ 404错误有明确说明
- [ ] ✅ 500错误有重试建议
- [ ] ✅ 数据验证工作正常

### 文档
- [ ] ✅ README已更新
- [ ] ✅ 版本号已更新
- [ ] ✅ 更新日志已添加

## 🎯 测试场景

### 场景1: 正常使用流程
1. 登录教务系统
2. 访问课程表页面
3. 点击"一键获取+解析"
4. 验证下载了两个文件：HTML和CSV
5. 打开CSV检查数据是否正确

### 场景2: 错误处理
1. 未登录状态下点击按钮
2. 验证是否显示"请先登录"提示
3. 登录后重试
4. 验证功能正常

### 场景3: 数据验证
1. 查看控制台日志
2. 检查是否有数据验证警告
3. 验证CSV中只包含有效数据

## 💡 实施建议

### 建议1: 逐步改进
不要一次性改动太多，每完成一个改进就：
1. 测试功能
2. 提交代码
3. 继续下一个

### 建议2: 保留备份
在开始修改前：
```bash
# 创建备份分支
git checkout -b backup-v2.0
git checkout main
```

### 建议3: 使用版本控制
每个改进都单独提交：
```bash
git add npu-course-picker.user.js
git commit -m "feat: 改进错误处理，添加详细错误信息"

git add npu-course-picker.user.js
git commit -m "feat: 添加数据验证功能"
```

## 🔧 常见问题

### Q1: 改进后脚本不工作了？
**A**: 检查浏览器控制台是否有语法错误，使用在线JavaScript检查工具验证语法。

### Q2: 如何测试错误处理？
**A**: 可以临时修改API URL来模拟错误，或者在未登录状态测试。

### Q3: 数据验证太严格，过滤了太多课程？
**A**: 调整 `validateCourse` 函数的验证规则，使其更宽容。

## 📞 获取帮助

如果在实施过程中遇到问题：

1. **检查文档**: 查看 CODE_REVIEW.md 和 IMPROVEMENTS.md
2. **查看示例**: 文档中有完整的代码示例
3. **控制台调试**: 使用 console.log 输出中间结果
4. **分步测试**: 一次只改一个功能

## 🎉 完成后

当您完成所有改进后：

1. 更新脚本文件中的版本号（在文件头部的 @version 字段）
2. 在 README 中更新版本日志
3. 提交代码并创建 git tag（例如：`git tag v2.1.0`）
4. 考虑分享到用户脚本社区（如 Greasy Fork）

---

**祝您改进顺利！如有任何问题，欢迎随时查阅文档。** 🚀

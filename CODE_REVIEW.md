# 西工大课程表下载和解析工具 - 代码审查报告

## 项目概述

这是一个用于下载和解析西北工业大学教务系统课程表的浏览器用户脚本（Tampermonkey）。主要功能包括：
- 从教务系统API获取课程表HTML数据
- 解析课程表并生成CSV文件
- 提供友好的用户界面和快捷键操作

## 代码质量评价

### ✅ 优点

1. **功能完整**: 提供了完整的课程表下载和解析功能
2. **用户友好**: 有清晰的UI按钮和快捷键支持
3. **错误处理**: 包含了基本的错误处理和用户提示
4. **代码注释**: 有一定的代码注释，便于理解
5. **多种获取方式**: 支持自动识别和手动输入参数

### ⚠️ 需要改进的问题

## 1. 文件命名问题

**问题**: 主文件名为 `DownLoadCourse.js.js` (双重.js扩展名)

**影响**: 
- 文件名不规范，可能导致混淆
- 违反命名规范

**建议**: 
```bash
# 重命名文件为
DownloadCourse.js
# 或者
npu-course-picker.user.js  # 推荐的用户脚本命名方式
```

## 2. 代码结构问题

### 问题 2.1: 未使用严格的模块化

**当前代码**: 所有功能都在一个立即执行函数中
```javascript
(function() {
    'use strict';
    // 800+ 行代码
})();
```

**建议**: 考虑将功能分解为独立的模块
```javascript
// 配置模块
const CONFIG = {
    API_BASE_URL: 'https://jwxt.nwpu.edu.cn',
    TIMEOUT: 10000,
    // ...
};

// UI模块
const UIManager = {
    addControlButtons() { /* ... */ },
    showNotification() { /* ... */ }
};

// 数据获取模块
const DataFetcher = {
    getCurrentSemester() { /* ... */ },
    getStudentAssoc() { /* ... */ }
};
```

### 问题 2.2: 函数过长

**示例**: `parseCourseTableFromHTML` 函数有143行代码
**建议**: 拆分为更小的函数
```javascript
// 拆分前
function parseCourseTableFromHTML(container) {
    // 143行代码
}

// 拆分后
function parseCourseTableFromHTML(container) {
    const table = findCourseTable(container);
    const weekdayMap = buildWeekdayMap(table);
    const courses = extractCourses(table, weekdayMap);
    return courses;
}

function findCourseTable(container) { /* ... */ }
function buildWeekdayMap(table) { /* ... */ }
function extractCourses(table, weekdayMap) { /* ... */ }
```

## 3. 变量命名问题

### 问题 3.1: 使用中文作为对象键名

**当前代码**:
```javascript
courses.push({
    '课程名称': courseName,
    '星期': weekday,
    '开始节数': periodStart,
    '结束节数': periodEnd,
    '老师': teacher,
    '地点': location,
    '周数': weekRange
});
```

**问题**: 
- 中文键名在某些环境下可能导致兼容性问题
- 不符合JavaScript最佳实践

**建议**:
```javascript
// 使用英文键名
const course = {
    name: courseName,
    weekday: weekday,
    startPeriod: periodStart,
    endPeriod: periodEnd,
    teacher: teacher,
    location: location,
    weeks: weekRange
};

// 在导出CSV时转换为中文表头
const HEADERS = {
    name: '课程名称',
    weekday: '星期',
    startPeriod: '开始节数',
    endPeriod: '结束节数',
    teacher: '老师',
    location: '地点',
    weeks: '周数'
};
```

## 4. 错误处理问题

### 问题 4.1: 某些错误没有正确处理

**示例**:
```javascript
// 第373行
const safeFilename = String(filename || 'course-table').replace(/[^a-zA-Z0-9\u4e00-\u9fa5\-_]/g, '_');
```

**问题**: 如果filename是undefined或null，可能导致意外行为

**建议**:
```javascript
function sanitizeFilename(filename) {
    if (!filename || typeof filename !== 'string') {
        return 'course-table';
    }
    return filename.replace(/[^a-zA-Z0-9\u4e00-\u9fa5\-_]/g, '_');
}

const safeFilename = sanitizeFilename(filename);
```

### 问题 4.2: fetch错误处理不够详细

**当前代码**:
```javascript
if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
}
```

**建议**: 提供更详细的错误信息
```javascript
if (!response.ok) {
    let errorMsg = `HTTP错误! 状态码: ${response.status}`;
    if (response.status === 401) {
        errorMsg += ' - 未授权，请先登录教务系统';
    } else if (response.status === 404) {
        errorMsg += ' - 未找到课程表数据';
    } else if (response.status === 500) {
        errorMsg += ' - 服务器错误，请稍后重试';
    }
    throw new Error(errorMsg);
}
```

## 5. 代码重复问题

### 问题 5.1: 相似的选择器查找逻辑重复

**示例**: `getCurrentSemester` 和 `getStudentAssoc` 函数中有类似的模式

**建议**: 提取公共函数
```javascript
function findElementBySelectors(selectors) {
    for (let selector of selectors) {
        const element = document.querySelector(selector);
        if (element) {
            return element;
        }
    }
    return null;
}

function getCurrentSemester() {
    const selectors = [
        '#allSemesters',
        'select[name="semester"]',
        // ...
    ];
    const element = findElementBySelectors(selectors);
    // ...
}
```

## 6. 性能优化建议

### 问题 6.1: 多次DOM查询

**当前代码**: 在多个地方重复查询DOM
```javascript
document.querySelector('table.courseTable')
document.querySelector('.course-table')
document.querySelector('#courseTable')
```

**建议**: 缓存查询结果
```javascript
const DOMCache = {
    courseTable: null,
    
    getCourseTable() {
        if (!this.courseTable) {
            this.courseTable = document.querySelector('table.courseTable') ||
                              document.querySelector('.course-table') ||
                              document.querySelector('#courseTable');
        }
        return this.courseTable;
    },
    
    clear() {
        this.courseTable = null;
    }
};
```

### 问题 6.2: 不必要的字符串拼接

**当前代码** (第456行):
```javascript
const headers = ['课程名称', '星期', '开始节数', '结束节数', '老师', '地点', '周数'];
const csvRows = [headers.join(',')];

courses.forEach(course => {
    const row = headers.map(header => {
        // ...
    });
    csvRows.push(row.join(','));
});

const csvContent = csvRows.join('\n');
```

**优化**: 对于大量数据，使用数组更高效

## 7. 安全性问题

### 问题 7.1: 没有验证API响应

**当前代码**:
```javascript
const responseText = await response.text();
let courseData = null;
try {
    courseData = JSON.parse(responseText);
} catch (error) {
    console.log('响应不是JSON格式，直接使用原始内容:', error);
}
```

**建议**: 验证响应数据结构
```javascript
function validateCourseData(data) {
    if (!data || typeof data !== 'object') {
        throw new Error('无效的课程数据格式');
    }
    
    if (!data.studentTableVm) {
        console.warn('数据中缺少studentTableVm字段');
    }
    
    return true;
}

try {
    courseData = JSON.parse(responseText);
    validateCourseData(courseData);
} catch (error) {
    console.error('数据验证失败:', error);
    // 处理错误
}
```

### 问题 7.2: XSS风险

**当前代码**: 直接使用innerHTML
```javascript
const tempDiv = document.createElement('div');
tempDiv.innerHTML = htmlContent;
```

**建议**: 使用更安全的方法或添加内容验证
```javascript
// 使用DOMParser
const parser = new DOMParser();
const doc = parser.parseFromString(htmlContent, 'text/html');
const courses = parseCourseTableFromHTML(doc);
```

## 8. 文档问题

### 问题 8.1: README中的版本号不一致

**README.md**: 
```markdown
### v1.0 (当前版本)
---
V 1.1
```

**DownLoadCourse.js.js**:
```javascript
// @version      2.0
```

**建议**: 统一版本号管理
- 使用语义化版本 (Semantic Versioning)
- 保持README和代码中的版本号同步

### 问题 8.2: 缺少开发文档

**建议**: 添加以下文档
1. `CONTRIBUTING.md` - 贡献指南
2. `CHANGELOG.md` - 变更日志
3. `API.md` - API文档（如果适用）

## 9. 功能增强建议

### 9.1 添加配置选项

```javascript
const userConfig = {
    autoDownload: true,          // 是否自动下载
    csvDelimiter: ',',           // CSV分隔符
    dateFormat: 'YYYY-MM-DD',    // 日期格式
    includeWeekends: false       // 是否包含周末课程
};
```

### 9.2 添加数据验证

```javascript
function validateCourse(course) {
    const required = ['课程名称', '星期', '开始节数', '结束节数'];
    for (let field of required) {
        if (!course[field]) {
            console.warn(`课程缺少必要字段: ${field}`, course);
            return false;
        }
    }
    return true;
}

// 在生成CSV前过滤无效课程
const validCourses = courses.filter(validateCourse);
```

### 9.3 添加导出选项

```javascript
// 支持多种导出格式
function exportCourses(courses, format = 'csv') {
    switch (format) {
        case 'csv':
            return generateCSV(courses);
        case 'json':
            return generateJSON(courses);
        case 'ics':
            return generateICS(courses);  // iCalendar格式
        default:
            throw new Error(`不支持的格式: ${format}`);
    }
}
```

### 9.4 添加单元测试

**建议**: 使用Jest或Mocha添加测试
```javascript
// test/parser.test.js
describe('parseCourseTableFromHTML', () => {
    test('should parse valid course table', () => {
        const html = '<table>...</table>';
        const courses = parseCourseTableFromHTML(html);
        expect(courses).toHaveLength(10);
    });
    
    test('should handle empty table', () => {
        const html = '<table></table>';
        const courses = parseCourseTableFromHTML(html);
        expect(courses).toHaveLength(0);
    });
});
```

## 10. 代码风格问题

### 问题 10.1: 不一致的字符串引号

**当前代码**: 混合使用单引号和双引号
```javascript
'use strict';          // 单引号
console.log("test");   // 双引号
```

**建议**: 统一使用单引号或双引号
```javascript
// 推荐使用单引号
'use strict';
console.log('test');
```

### 问题 10.2: 不一致的函数声明方式

**当前代码**: 混合使用函数声明和函数表达式
```javascript
function addControlButtons() { }     // 函数声明
const parseButton = () => { }        // 箭头函数
```

**建议**: 保持一致性
```javascript
// 使用函数声明（提升特性）
function addControlButtons() { }
function parseFromCurrentPage() { }

// 或者统一使用const + 箭头函数
const addControlButtons = () => { };
const parseFromCurrentPage = () => { };
```

## 11. 可访问性问题

### 问题 11.1: 按钮缺少ARIA标签

**当前代码**:
```javascript
const fetchButton = document.createElement('button');
fetchButton.innerHTML = '📥 获取课程表HTML';
```

**建议**: 添加可访问性属性
```javascript
const fetchButton = document.createElement('button');
fetchButton.innerHTML = '📥 获取课程表HTML';
fetchButton.setAttribute('aria-label', '获取课程表HTML');
fetchButton.setAttribute('title', '从教务系统下载课程表HTML文件');
```

## 总结与建议优先级

### 🔴 高优先级（必须修复）

1. **文件命名**: 修改 `DownLoadCourse.js.js` 为标准命名
2. **错误处理**: 改进fetch错误处理，提供更友好的错误信息
3. **版本号统一**: 同步README和代码中的版本号

### 🟡 中优先级（应该改进）

4. **代码结构**: 将大函数拆分为小函数
5. **变量命名**: 考虑使用英文键名并在导出时转换
6. **安全性**: 使用DOMParser替代innerHTML
7. **代码重复**: 提取公共函数减少重复

### 🟢 低优先级（可以考虑）

8. **性能优化**: DOM查询缓存
9. **功能增强**: 添加配置选项、多种导出格式
10. **测试**: 添加单元测试
11. **文档**: 完善开发文档

## 最佳实践建议

1. **使用ESLint**: 添加代码检查工具
2. **使用Prettier**: 统一代码格式
3. **版本控制**: 使用git标签管理版本
4. **持续集成**: 设置GitHub Actions自动检查代码质量

## 示例改进代码

```javascript
// config.js - 配置管理
const CONFIG = {
    API_BASE_URL: 'https://jwxt.nwpu.edu.cn',
    ENDPOINTS: {
        COURSE_TABLE: '/student/for-std/course-table',
        PRINT_DATA: '/semester/{semester}/print-data/{studentId}'
    },
    TIMEOUT: 10000,
    CSV_HEADERS: {
        name: '课程名称',
        weekday: '星期',
        startPeriod: '开始节数',
        endPeriod: '结束节数',
        teacher: '老师',
        location: '地点',
        weeks: '周数'
    }
};

// utils.js - 工具函数
const Utils = {
    sanitizeFilename(filename) {
        if (!filename || typeof filename !== 'string') {
            return 'course-table';
        }
        return filename.replace(/[^a-zA-Z0-9\u4e00-\u9fa5\-_]/g, '_');
    },
    
    downloadFile(content, filename, mimeType) {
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
};

// 使用示例
Utils.downloadFile(csvContent, 'courses.csv', 'text/csv;charset=utf-8');
```

---

**总体评价**: ⭐⭐⭐⭐ (4/5星)

这是一个功能完整且实用的工具，代码质量良好。主要改进空间在于代码结构、错误处理和文档完善。按照上述建议进行改进后，可以成为一个更加健壮和易维护的项目。

# 项目改进建议

## 已完成的改进 ✅

1. **文件重命名**: 将 `DownLoadCourse.js.js` 重命名为 `npu-course-picker.user.js`
   - 遵循用户脚本标准命名约定
   - 避免双重扩展名的混淆

2. **版本号统一**: 更新README中的版本号与代码保持一致（v2.0）

3. **添加.gitignore**: 防止提交不必要的文件

4. **代码审查文档**: 创建了详细的代码审查报告 `CODE_REVIEW.md`

## 推荐的后续改进（按优先级排序）

### 高优先级 🔴

#### 1. 改进错误处理和用户提示

**当前问题**: 错误信息不够详细

**建议改进**:
```javascript
// 在 fetchCourseTableFromUrl 函数中
if (!response.ok) {
    let errorMsg = `HTTP错误! 状态码: ${response.status}`;
    if (response.status === 401) {
        errorMsg += '\n\n请先登录教务系统';
    } else if (response.status === 404) {
        errorMsg += '\n\n未找到课程表数据，请检查学期ID和学生ID是否正确';
    } else if (response.status === 500) {
        errorMsg += '\n\n服务器错误，请稍后重试';
    }
    throw new Error(errorMsg);
}
```

#### 2. 添加数据验证

**建议**: 验证解析出的课程数据是否完整

```javascript
function validateCourse(course) {
    const required = ['课程名称', '星期', '开始节数', '结束节数'];
    const missing = required.filter(field => !course[field]);
    
    if (missing.length > 0) {
        console.warn(`课程缺少必要字段: ${missing.join(', ')}`, course);
        return false;
    }
    
    // 验证数据类型
    if (typeof course.星期 !== 'number' || course.星期 < 1 || course.星期 > 7) {
        console.warn('无效的星期数:', course.星期);
        return false;
    }
    
    return true;
}

// 在生成CSV前
const validCourses = courses.filter(validateCourse);
if (validCourses.length < courses.length) {
    showNotification(`警告: ${courses.length - validCourses.length} 门课程数据不完整`, 'error');
}
generateCSV(validCourses);
```

#### 3. 使用更安全的DOM操作

**当前问题**: 使用 `innerHTML` 可能有XSS风险

**建议改进**:
```javascript
// 在 processAllInOne 函数中
// 替换 tempDiv.innerHTML = htmlContent;
const parser = new DOMParser();
const doc = parser.parseFromString(htmlContent, 'text/html');
const courses = parseCourseTableFromHTML(doc);
```

### 中优先级 🟡

#### 4. 代码重构 - 提取公共函数

**示例**: 减少代码重复

```javascript
// 提取公共的DOM查询函数
function findElementBySelectors(selectors) {
    for (let selector of selectors) {
        const element = document.querySelector(selector);
        if (element) {
            console.log(`找到元素: ${selector}`);
            return element;
        }
    }
    console.log('未找到元素');
    return null;
}

// 在 getCurrentSemester 中使用
function getCurrentSemester() {
    console.log('正在查找学期信息...');
    
    // 优先从JavaScript变量获取
    if (window.semesterId) {
        return { value: window.semesterId, text: window.semesterId };
    }
    
    // 使用公共函数查找元素
    const selectors = [
        '#allSemesters',
        'select[name="semester"]',
        'select[id*="semester"]',
        '.semester-select'
    ];
    
    const element = findElementBySelectors(selectors);
    if (element) {
        const option = element.querySelector('option[selected]') || 
                      element.options[element.selectedIndex];
        if (option && option.value) {
            return { value: option.value, text: option.textContent.trim() };
        }
    }
    
    return null;
}
```

#### 5. 添加配置管理

**建议**: 让用户可以自定义配置

```javascript
// 添加配置对象
const UserConfig = {
    // 默认配置
    defaults: {
        autoDownload: true,
        csvDelimiter: ',',
        includeEmptyCourses: false,
        dateFormat: 'YYYY-MM-DD'
    },
    
    // 加载配置
    load() {
        const saved = localStorage.getItem('npu-course-picker-config');
        return saved ? { ...this.defaults, ...JSON.parse(saved) } : this.defaults;
    },
    
    // 保存配置
    save(config) {
        localStorage.setItem('npu-course-picker-config', JSON.stringify(config));
    },
    
    // 获取当前配置
    get() {
        return this.load();
    }
};

// 使用配置
const config = UserConfig.get();
if (config.autoDownload) {
    // 自动下载
}
```

#### 6. 拆分大函数

**建议**: 将 `parseCourseTableFromHTML` 函数拆分

```javascript
// 主函数
function parseCourseTableFromHTML(container) {
    const table = findCourseTable(container);
    if (!table) return [];
    
    const weekdayMap = buildWeekdayMap(table);
    const courses = extractCoursesFromTable(table, weekdayMap);
    
    return courses;
}

// 子函数1: 查找课程表
function findCourseTable(container) {
    const selectors = [
        'table.courseTable',
        '.course-table table',
        '#courseTable',
        'table'
    ];
    
    for (let selector of selectors) {
        const table = container.querySelector(selector);
        if (table) {
            console.log(`找到课程表: ${selector}`);
            return table;
        }
    }
    
    console.error('未找到课程表');
    return null;
}

// 子函数2: 构建星期映射
function buildWeekdayMap(table) {
    const headers = Array.from(table.querySelectorAll('thead th'));
    const weekdayMap = {};
    const weekdays = ['', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六', '星期日'];
    
    headers.forEach((th, index) => {
        const text = th.textContent.trim();
        for (let i = 1; i <= 7; i++) {
            if (text.includes(weekdays[i])) {
                weekdayMap[index] = i;
                break;
            }
        }
    });
    
    return weekdayMap;
}

// 子函数3: 提取课程
function extractCoursesFromTable(table, weekdayMap) {
    const courses = [];
    const courseCells = table.querySelectorAll('div.tdHtml');
    
    courseCells.forEach(cell => {
        const cellCourses = parseCourseCell(cell, weekdayMap);
        courses.push(...cellCourses);
    });
    
    return courses;
}

// 子函数4: 解析单个课程单元格
function parseCourseCell(cell, weekdayMap) {
    // ... 具体解析逻辑
}
```

### 低优先级 🟢

#### 7. 添加单元测试

**建议**: 创建测试文件

```javascript
// test/parser.test.js (示例，需要测试框架)
describe('课程表解析测试', () => {
    test('应该正确解析有效的课程表', () => {
        const mockHTML = `
            <table class="courseTable">
                <thead>
                    <tr><th>节次</th><th>星期一</th></tr>
                </thead>
                <tbody>
                    <tr>
                        <td>1-2</td>
                        <td>
                            <div class="tdHtml">
                                <div class="course-name">高等数学</div>
                                (1~16周)(1-2节) 长安校区 教A101 张老师
                            </div>
                        </td>
                    </tr>
                </tbody>
            </table>
        `;
        
        const parser = new DOMParser();
        const doc = parser.parseFromString(mockHTML, 'text/html');
        const courses = parseCourseTableFromHTML(doc);
        
        expect(courses).toHaveLength(1);
        expect(courses[0].课程名称).toBe('高等数学');
        expect(courses[0].星期).toBe(1);
    });
    
    test('应该处理空课程表', () => {
        const mockHTML = '<table class="courseTable"></table>';
        const parser = new DOMParser();
        const doc = parser.parseFromString(mockHTML, 'text/html');
        const courses = parseCourseTableFromHTML(doc);
        
        expect(courses).toHaveLength(0);
    });
});
```

#### 8. 添加导出选项

**建议**: 支持多种导出格式

```javascript
// 添加JSON导出
function generateJSON(courses) {
    const json = JSON.stringify(courses, null, 2);
    Utils.downloadFile(json, 'courses.json', 'application/json;charset=utf-8');
}

// 添加iCalendar导出（用于日历应用）
function generateICS(courses) {
    let icsContent = [
        'BEGIN:VCALENDAR',
        'VERSION:2.0',
        'PRODID:-//NPU Course Picker//CN'
    ];
    
    courses.forEach(course => {
        // 生成iCalendar事件
        icsContent.push('BEGIN:VEVENT');
        icsContent.push(`SUMMARY:${course.课程名称}`);
        icsContent.push(`LOCATION:${course.地点}`);
        // ... 更多字段
        icsContent.push('END:VEVENT');
    });
    
    icsContent.push('END:VCALENDAR');
    
    Utils.downloadFile(
        icsContent.join('\r\n'), 
        'courses.ics', 
        'text/calendar;charset=utf-8'
    );
}

// 在UI中添加选择器
const formatSelect = document.createElement('select');
formatSelect.innerHTML = `
    <option value="csv">CSV格式</option>
    <option value="json">JSON格式</option>
    <option value="ics">日历格式(ICS)</option>
`;
```

#### 9. 改进UI界面

**建议**: 添加设置面板

```javascript
function createSettingsPanel() {
    const panel = document.createElement('div');
    panel.id = 'settings-panel';
    panel.style.cssText = `
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background: white;
        padding: 20px;
        border-radius: 8px;
        box-shadow: 0 4px 20px rgba(0,0,0,0.3);
        z-index: 10002;
        display: none;
    `;
    
    panel.innerHTML = `
        <h3>设置</h3>
        <label>
            <input type="checkbox" id="auto-download"> 自动下载
        </label>
        <label>
            CSV分隔符: <input type="text" id="csv-delimiter" value=",">
        </label>
        <button id="save-settings">保存</button>
        <button id="close-settings">关闭</button>
    `;
    
    document.body.appendChild(panel);
    
    // 绑定事件
    document.getElementById('save-settings').addEventListener('click', () => {
        const config = {
            autoDownload: document.getElementById('auto-download').checked,
            csvDelimiter: document.getElementById('csv-delimiter').value
        };
        UserConfig.save(config);
        showNotification('设置已保存', 'success');
    });
}
```

#### 10. 性能优化

**建议**: 缓存DOM查询结果

```javascript
const DOMCache = {
    _cache: new Map(),
    
    get(key, selector) {
        if (!this._cache.has(key)) {
            const element = document.querySelector(selector);
            this._cache.set(key, element);
        }
        return this._cache.get(key);
    },
    
    clear() {
        this._cache.clear();
    }
};

// 使用示例
const courseTable = DOMCache.get('courseTable', 'table.courseTable');
```

## 代码质量工具推荐

### 1. ESLint（代码检查）

创建 `.eslintrc.json`:
```json
{
  "env": {
    "browser": true,
    "es2021": true
  },
  "extends": "eslint:recommended",
  "parserOptions": {
    "ecmaVersion": 12,
    "sourceType": "script"
  },
  "rules": {
    "indent": ["error", 4],
    "quotes": ["error", "single"],
    "semi": ["error", "always"]
  }
}
```

### 2. Prettier（代码格式化）

创建 `.prettierrc`:
```json
{
  "printWidth": 100,
  "tabWidth": 4,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "none"
}
```

## 文档改进建议

### 1. 添加贡献指南（CONTRIBUTING.md）

```markdown
# 贡献指南

感谢您对本项目的关注！

## 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 代码规范

- 使用4个空格缩进
- 使用单引号
- 函数和变量使用驼峰命名
- 添加必要的注释

## 测试

在提交PR前，请确保：
- 代码通过ESLint检查
- 功能正常工作
- 没有破坏现有功能
```

### 2. 添加变更日志（CHANGELOG.md）

```markdown
# 变更日志

## [2.0.0] - 2024-XX-XX

### 新增
- 一键获取和解析功能
- 快捷键支持
- 调试信息功能

### 改进
- 重命名文件为标准用户脚本命名
- 改进错误处理
- 优化CSV解析算法

### 修复
- 修复HTML获取的bug
```

## 总结

这些改进建议可以让项目：
1. ✅ 更加健壮和稳定
2. ✅ 更容易维护和扩展
3. ✅ 提供更好的用户体验
4. ✅ 遵循最佳实践

建议优先实现高优先级的改进，然后根据实际需求和时间逐步完成中低优先级的改进。

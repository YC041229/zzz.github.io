<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>zyc的文件管理系统</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            height: 100vh;
            overflow: hidden;
        }

        .app-container {
            height: 100vh;
            display: flex;
            flex-direction: column;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(20px);
        }

        .header {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            padding: 15px 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .header h1 {
            color: white;
            font-size: 1.2rem;
            font-weight: 600;
        }

        .header-actions {
            display: flex;
            gap: 10px;
        }

        .action-btn {
            background: rgba(255, 255, 255, 0.2);
            border: none;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            color: white;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .action-btn:hover {
            background: rgba(255, 255, 255, 0.3);
            transform: scale(1.1);
        }

        .breadcrumb {
            background: rgba(255, 255, 255, 0.1);
            padding: 10px 20px;
            color: white;
            font-size: 0.9rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            white-space: nowrap;
            overflow-x: auto;
        }

        .main-content {
            flex: 1;
            overflow-y: auto;
            padding: 0;
        }

        .file-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
            gap: 15px;
            padding: 20px;
        }

        .file-item {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 15px 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 1px solid rgba(255, 255, 255, 0.1);
            position: relative;
            overflow: hidden;
        }

        .file-item:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.25);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        .file-icon {
            font-size: 2.5rem;
            margin-bottom: 8px;
            display: block;
        }

        .file-name {
            color: white;
            font-size: 0.8rem;
            font-weight: 500;
            word-break: break-word;
            line-height: 1.2;
        }

        .file-size {
            color: rgba(255, 255, 255, 0.7);
            font-size: 0.7rem;
            margin-top: 4px;
        }

        .bottom-toolbar {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
            padding: 15px 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            display: flex;
            justify-content: space-around;
            align-items: center;
        }

        .toolbar-btn {
            background: none;
            border: none;
            color: white;
            font-size: 1.5rem;
            cursor: pointer;
            padding: 10px;
            border-radius: 10px;
            transition: all 0.3s ease;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
        }

        .toolbar-btn:hover {
            background: rgba(255, 255, 255, 0.2);
        }

        .toolbar-btn span {
            font-size: 0.7rem;
        }

        .modal {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(5px);
            z-index: 1000;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal.show {
            display: flex;
        }

        .modal-content {
            background: white;
            border-radius: 20px;
            padding: 25px;
            max-width: 300px;
            width: 100%;
            text-align: center;
            animation: modalSlideIn 0.3s ease;
        }

        @keyframes modalSlideIn {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal h3 {
            margin-bottom: 15px;
            color: #333;
        }

        .modal input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 10px;
            margin-bottom: 15px;
            font-size: 1rem;
        }

        .modal-buttons {
            display: flex;
            gap: 10px;
            justify-content: center;
        }

        .modal-btn {
            padding: 10px 20px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .modal-btn.primary {
            background: #667eea;
            color: white;
        }

        .modal-btn.primary:hover {
            background: #5a6fd8;
        }

        .modal-btn.secondary {
            background: #ddd;
            color: #333;
        }

        .modal-btn.secondary:hover {
            background: #ccc;
        }

        .empty-state {
            text-align: center;
            color: white;
            padding: 50px 20px;
        }

        .empty-state .icon {
            font-size: 4rem;
            margin-bottom: 20px;
            opacity: 0.5;
        }

        .empty-state h3 {
            margin-bottom: 10px;
            opacity: 0.8;
        }

        .empty-state p {
            opacity: 0.6;
        }

        /* 文件类型图标颜色 */
        .icon-folder { color: #FFD700; }
        .icon-image { color: #FF6B6B; }
        .icon-document { color: #4ECDC4; }
        .icon-video { color: #A8E6CF; }
        .icon-audio { color: #FFB6C1; }
        .icon-archive { color: #DDA0DD; }
        .icon-default { color: #87CEEB; }

        @media (max-width: 480px) {
            .file-grid {
                grid-template-columns: repeat(3, 1fr);
                gap: 12px;
                padding: 15px;
            }
            
            .file-item {
                padding: 12px 8px;
            }
            
            .file-icon {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- 顶部标题栏 -->
        <div class="header">
            <h1>zyc的文件管理系统</h1>
            <div class="header-actions">
                <button class="action-btn" onclick="toggleView()">⚏</button>
                <button class="action-btn" onclick="showCreateModal()">+</button>
            </div>
        </div>

        <!-- 面包屑导航 -->
        <div class="breadcrumb" id="breadcrumb">
            / 根目录
        </div>

        <!-- 主内容区 -->
        <div class="main-content">
            <div class="file-grid" id="fileGrid">
                <!-- 文件项目将通过JavaScript动态生成 -->
            </div>
        </div>

        <!-- 底部工具栏 -->
        <div class="bottom-toolbar">
            <button class="toolbar-btn" onclick="goHome()">
                🏠
                <span>主页</span>
            </button>
            <button class="toolbar-btn" onclick="goBack()">
                ⬅️
                <span>返回</span>
            </button>
            <button class="toolbar-btn" onclick="refresh()">
                🔄
                <span>刷新</span>
            </button>
            <button class="toolbar-btn" onclick="showCreateModal()">
                📁
                <span>新建</span>
            </button>
        </div>
    </div>

    <!-- 创建文件夹模态框 -->
    <div class="modal" id="createModal">
        <div class="modal-content">
            <h3>新建文件夹</h3>
            <input type="text" id="folderName" placeholder="输入文件夹名称">
            <div class="modal-buttons">
                <button class="modal-btn secondary" onclick="hideCreateModal()">取消</button>
                <button class="modal-btn primary" onclick="createFolder()">创建</button>
            </div>
        </div>
    </div>

    <script>
        // 模拟文件系统数据结构
        var fileSystem = {
            '/': {
                type: 'folder',
                name: '根目录',
                children: {
                    'Documents': {
                        type: 'folder',
                        name: 'Documents',
                        children: {
                            'resume.pdf': { type: 'file', name: '模电.pdf', size: '2.5 MB', icon: '📄' },
                            'report.docx': { type: 'file', name: '数电.docx', size: '1.2 MB', icon: '📝' }
                        }
                    },
                    'Pictures': {
                        type: 'folder',
                        name: 'Pictures',
                        children: {
                            'vacation.jpg': { type: 'file', name: '风景.jpg', size: '5.3 MB', icon: '🖼️' },
                            'profile.png': { type: 'file', name: '及你太美.png', size: '800 KB', icon: '🖼️' }
                        }
                    },
                    'Music': {
                        type: 'folder',
                        name: 'Music',
                        children: {
                            'song1.mp3': { type: 'file', name: '晴天.mp3', size: '4.2 MB', icon: '🎵' },
                            
                            'track1.mp3': { type: 'file', name: '有何不可.mp3', size: '3.8 MB', icon: '🎵' },
                                
                            }
                        }
                    },
                    'Videos': {
                        type: 'folder',
                        name: 'Videos',
                        children: {
                            'demo.mp4': { type: 'file', name: 'demo.mp4', size: '25.6 MB', icon: '🎬' }
                        }
                    },
                    'Downloads': {
                        type: 'folder',
                        name: 'Downloads',
                        children: {
                            'installer.exe': { type: 'file', name: 'zyc installer.exe', size: '12.4 MB', icon: '⚙️' },
                            'archive.zip': { type: 'file', name: 'bjfu.zip', size: '8.9 MB', icon: '📦' }
                        }
                    }
                }
            }
        ;

        var currentPath = '/';
        var pathHistory = ['/'];
        var isGridView = true;

        // 获取文件图标
        function getFileIcon(fileName, type) {
            if (type === 'folder') return '📁';
            
            var ext = fileName.split('.').pop().toLowerCase();
            var iconMap = {
                // 图片
                'jpg': '🖼️', 'jpeg': '🖼️', 'png': '🖼️', 'gif': '🖼️', 'bmp': '🖼️', 'svg': '🖼️',
                // 文档
                'pdf': '📄', 'doc': '📝', 'docx': '📝', 'txt': '📄', 'rtf': '📄',
                // 视频
                'mp4': '🎬', 'avi': '🎬', 'mov': '🎬', 'mkv': '🎬', 'wmv': '🎬',
                // 音频
                'mp3': '🎵', 'wav': '🎵', 'flac': '🎵', 'aac': '🎵',
                // 压缩包
                'zip': '📦', 'rar': '📦', '7z': '📦', 'tar': '📦',
                // 可执行文件
                'exe': '⚙️', 'msi': '⚙️', 'deb': '⚙️', 'dmg': '⚙️'
            };
            
            return iconMap[ext] || '📄';
        }

        // 获取文件图标CSS类
        function getIconClass(fileName, type) {
            if (type === 'folder') return 'icon-folder';
            
            var ext = fileName.split('.').pop().toLowerCase();
            if (['jpg', 'jpeg', 'png', 'gif', 'bmp', 'svg'].indexOf(ext) !== -1) return 'icon-image';
            if (['pdf', 'doc', 'docx', 'txt', 'rtf'].indexOf(ext) !== -1) return 'icon-document';
            if (['mp4', 'avi', 'mov', 'mkv', 'wmv'].indexOf(ext) !== -1) return 'icon-video';
            if (['mp3', 'wav', 'flac', 'aac'].indexOf(ext) !== -1) return 'icon-audio';
            if (['zip', 'rar', '7z', 'tar'].indexOf(ext) !== -1) return 'icon-archive';
            
            return 'icon-default';
        }

        // 获取当前路径下的文件
        function getCurrentFiles() {
            var current = fileSystem['/'];
            if (currentPath !== '/') {
                var pathParts = currentPath.split('/').filter(function(part) { return part !== ''; });
                for (var i = 0; i < pathParts.length; i++) {
                    var part = pathParts[i];
                    if (current.children && current.children[part]) {
                        current = current.children[part];
                    } else {
                        return {};
                    }
                }
            }
            return current.children || {};
        }

        // 渲染文件列表
        function renderFiles() {
            var fileGrid = document.getElementById('fileGrid');
            var files = getCurrentFiles();
            
            if (Object.keys(files).length === 0) {
                fileGrid.innerHTML = '<div class="empty-state" style="grid-column: 1 / -1;"><div class="icon">📂</div><h3>文件夹为空</h3><p>这个文件夹还没有任何内容</p></div>';
                return;
            }

            fileGrid.innerHTML = '';
            
            // 先显示文件夹，再显示文件
            var sortedFiles = Object.keys(files).map(function(key) {
                return [key, files[key]];
            }).sort(function(a, b) {
                if (a[1].type !== b[1].type) {
                    return a[1].type === 'folder' ? -1 : 1;
                }
                return a[1].name.localeCompare(b[1].name);
            });

            for (var i = 0; i < sortedFiles.length; i++) {
                var key = sortedFiles[i][0];
                var file = sortedFiles[i][1];
                
                var fileItem = document.createElement('div');
                fileItem.className = 'file-item';
                fileItem.onclick = (function(k, f) {
                    return function() { handleFileClick(k, f); };
                })(key, file);
                
                var icon = getFileIcon(file.name, file.type);
                var iconClass = getIconClass(file.name, file.type);
                
                fileItem.innerHTML = '<span class="file-icon ' + iconClass + '">' + icon + '</span>' +
                    '<div class="file-name">' + file.name + '</div>' +
                    (file.size ? '<div class="file-size">' + file.size + '</div>' : '');
                
                fileGrid.appendChild(fileItem);
            }
        }

        // 处理文件点击事件
        function handleFileClick(key, file) {
            if (file.type === 'folder') {
                navigateToFolder(key);
            } else {
                // 模拟打开文件
                alert('正在打开文件: ' + file.name);
            }
        }

        // 导航到文件夹
        function navigateToFolder(folderName) {
            var newPath = currentPath === '/' ? '/' + folderName : currentPath + '/' + folderName;
            currentPath = newPath;
            pathHistory.push(currentPath);
            updateBreadcrumb();
            renderFiles();
        }

        // 更新面包屑导航
        function updateBreadcrumb() {
            var breadcrumb = document.getElementById('breadcrumb');
            if (currentPath === '/') {
                breadcrumb.textContent = '/ 根目录';
            } else {
                var parts = currentPath.split('/').filter(function(part) { return part !== ''; });
                breadcrumb.textContent = '/ ' + parts.join(' / ');
            }
        }

        // 返回上一级
        function goBack() {
            if (pathHistory.length > 1) {
                pathHistory.pop();
                currentPath = pathHistory[pathHistory.length - 1];
                updateBreadcrumb();
                renderFiles();
            }
        }

        // 回到主页
        function goHome() {
            currentPath = '/';
            pathHistory = ['/'];
            updateBreadcrumb();
            renderFiles();
        }

        // 刷新
        function refresh() {
            renderFiles();
            // 添加刷新动画效果
            var fileGrid = document.getElementById('fileGrid');
            fileGrid.style.opacity = '0.5';
            setTimeout(function() {
                fileGrid.style.opacity = '1';
            }, 200);
        }

        // 切换视图（网格/列表）
        function toggleView() {
            isGridView = !isGridView;
            var fileGrid = document.getElementById('fileGrid');
            if (isGridView) {
                fileGrid.style.gridTemplateColumns = 'repeat(auto-fill, minmax(100px, 1fr))';
            } else {
                fileGrid.style.gridTemplateColumns = '1fr';
            }
        }

        // 显示创建文件夹模态框
        function showCreateModal() {
            document.getElementById('createModal').classList.add('show');
            document.getElementById('folderName').focus();
        }

        // 隐藏创建文件夹模态框
        function hideCreateModal() {
            document.getElementById('createModal').classList.remove('show');
            document.getElementById('folderName').value = '';
        }

        // 创建文件夹
        function createFolder() {
            var folderName = document.getElementById('folderName').value.trim();
            if (!folderName) {
                alert('请输入文件夹名称');
                return;
            }

            // 获取当前目录并添加新文件夹
            var current = fileSystem['/'];
            if (currentPath !== '/') {
                var pathParts = currentPath.split('/').filter(function(part) { return part !== ''; });
                for (var i = 0; i < pathParts.length; i++) {
                    current = current.children[pathParts[i]];
                }
            }

            if (current.children[folderName]) {
                alert('文件夹已存在');
                return;
            }

            current.children[folderName] = {
                type: 'folder',
                name: folderName,
                children: {}
            };

            hideCreateModal();
            renderFiles();
        }

        // 初始化应用
        window.onload = function() {
            renderFiles();
            updateBreadcrumb();
            
            // 点击模态框背景关闭
            document.getElementById('createModal').addEventListener('click', function(e) {
                if (e.target.id === 'createModal') {
                    hideCreateModal();
                }
            });
        };
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no"/>
    <title>图片水印打码工具（单图 + 文件夹批量实时版）</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", sans-serif;
            background-color: #f5f7fa;
            color: #222;
            margin: 0;
            padding: 16px;
        }

        #container {
            max-width: 680px;
            margin: 20px auto;
            background: #fff;
            padding: 24px 28px;
            border-radius: 12px;
            box-shadow: 0 4px 18px rgba(0, 0, 0, 0.06);
        }

        h1 {
            margin: 0 0 8px 0;
            font-size: 24px;
        }

        article {
            font-size: 14px;
            color: #666;
            line-height: 1.6;
            margin-bottom: 18px;
        }

        .step-label {
            display: block;
            color: #165dff;
            font-size: 17px;
            font-weight: 600;
            margin-top: 18px;
            margin-bottom: 10px;
        }

        .row {
            margin-bottom: 12px;
            font-size: 15px;
            line-height: 30px;
        }

        .row > * {
            vertical-align: middle;
        }

        .row label {
            color: #222;
            display: inline-block;
            min-width: 60px;
            margin-right: 6px;
            font-size: 15px;
        }

        input#text {
            width: 100%;
            box-sizing: border-box;
            font-size: 16px;
            padding: 8px 10px;
            margin-bottom: 12px;
            border: 1px solid #ccc;
            border-radius: 6px;
        }

        input[type=range] {
            width: 260px;
            height: 18px;
            cursor: pointer;
        }

        .val-badge {
            display: inline-block;
            min-width: 52px;
            font-size: 13px;
            color: #444;
            margin-left: 8px;
            font-variant-numeric: tabular-nums;
        }

        .btn {
            padding: 7px 14px;
            font-size: 14px;
            cursor: pointer;
            border: 1px solid #165dff;
            border-radius: 6px;
            background: #165dff;
            color: #fff;
            margin-right: 8px;
        }

        .btn:hover {
            background: #0e42d2;
        }

        .btn-secondary {
            background: #f2f3f5;
            color: #222;
            border-color: #c9cdd4;
        }

        .btn-secondary:hover {
            background: #e5e6eb;
        }

        .btn:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        .status-box {
            margin-top: 8px;
            padding: 10px 12px;
            background: #f7f8fa;
            border-radius: 6px;
            font-size: 13px;
            color: #4e5969;
            line-height: 1.6;
        }

        .preview-toolbar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 10px;
        }

        .tip {
            font-size: 13px;
            color: #86909c;
            margin-bottom: 10px;
        }

        canvas {
            box-sizing: border-box;
            width: 100%;
            height: auto;
            border: 1px dashed #999;
            border-radius: 6px;
            cursor: pointer;
            background: #fafafa;
            display: block;
        }

        .progress-wrap {
            width: 100%;
            height: 8px;
            background: #e5e6eb;
            border-radius: 99px;
            overflow: hidden;
            margin-top: 8px;
            display: none;
        }

        .progress-bar {
            height: 100%;
            width: 0%;
            background: #165dff;
            transition: width 0.15s ease;
        }
    </style>
</head>
<body>
    <div id="container">
        <h1>图片水印打码工具</h1>
        <article>
            纯本地浏览器运行，图片不上传至任何服务器。支持<strong>单张图片打码</strong>以及<strong>整文件夹多图批量打码并另存到新文件夹</strong>，所有参数拖动进度条实时预览。
        </article>

        <!-- 第一步 -->
        <label class="step-label">第一步：选择单张图片 或 选择整个图片文件夹</label>
        <div class="row">
            <label for="image">单张图片</label>
            <input type="file" id="image" accept="image/*" autocomplete="off">
        </div>
        <div class="row">
            <label>批量目录</label>
            <button type="button" class="btn btn-secondary" id="pick-folder-btn">选择图片文件夹（支持多图）</button>
            <input type="file" id="folder-fallback" webkitdirectory directory multiple accept="image/*" style="display:none">
            <span id="folder-info" style="font-size:13px;color:#555;">未选择文件夹</span>
        </div>

        <!-- 第二步 -->
        <label class="step-label" for="text">第二步：输入水印文字并拖动进度条实时调整</label>
        <div class="row">
            <input type="text" id="text" placeholder="请输入水印文字（例如：仅限办理XX业务使用）" autocomplete="off" maxlength="30">

            <label for="color">颜色</label>
            <input type="color" id="color" autocomplete="off" value="#0000FF">
            <span class="val-badge" id="color-val">#0000FF</span><br>

            <label for="alpha">透明度</label>
            <input type="range" id="alpha" min="0" max="1" step="0.05" autocomplete="off" value="0.15">
            <span class="val-badge" id="alpha-val">0.15</span><br>

            <label for="angle">角度</label>
            <input type="range" id="angle" min="-90" max="90" step="3" autocomplete="off" value="45">
            <span class="val-badge" id="angle-val">45°</span><br>

            <label for="space">间隔</label>
            <input type="range" id="space" min="1" max="8" step="0.2" autocomplete="off" value="4">
            <span class="val-badge" id="space-val">4.0</span><br>

            <label for="size">字号</label>
            <input type="range" id="size" min="0.5" max="3" step="0.05" autocomplete="off" value="1">
            <span class="val-badge" id="size-val">1.00x</span>
        </div>

        <!-- 第三步 -->
        <label class="step-label">第三步：实时预览 与 导出保存</label>
        <div class="preview-toolbar">
            <div>
                <label for="auto-refresh" style="font-size:14px;">实时刷新</label>
                <input type="checkbox" id="auto-refresh" autocomplete="off" checked>
                <button id="refresh" type="button" class="btn btn-secondary" style="padding:4px 10px;" disabled>手动刷新</button>
            </div>
            <div id="batch-nav" style="display:none;">
                <button type="button" class="btn btn-secondary" id="prev-img" style="padding:4px 10px;">上一张</button>
                <span id="preview-index" style="font-size:13px;margin:0 6px;">1 / 1</span>
                <button type="button" class="btn btn-secondary" id="next-img" style="padding:4px 10px;">下一张</button>
            </div>
        </div>

        <div class="row" style="margin-top:8px;">
            <button type="button" class="btn" id="batch-export-btn" disabled>批量打码并全部另存到新文件夹</button>
            <button type="button" class="btn btn-secondary" id="single-download-btn" disabled>下载当前预览图</button>
        </div>

        <div class="status-box" id="status-box">
            状态：请选择单张图片或图片文件夹。拖动任意进度条时，下方预览图会实时更新水印。
            <div class="progress-wrap" id="progress-wrap">
                <div class="progress-bar" id="progress-bar"></div>
            </div>
        </div>

        <div class="tip" style="margin-top:10px;">提示：直接点击下方图片也可立即下载当前预览图。</div>
        <p id="graph"></p>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/coffeescript@2.7.0/lib/coffeescript-browser-compiler-legacy/coffeescript.js"></script>
    <script type="text/coffeescript">
        DEFAULTS =
            text: ""
            color: "#0000FF"
            alpha: "0.15"
            angle: "45"
            space: "4"
            size: "1"
            autoRefresh: true

        IMAGE_EXT_RE = /\.(jpg|jpeg|png|webp|bmp|gif)$/i

        $ = (id) -> document.getElementById(id)

        imageInput = $("image")
        pickFolderBtn = $("pick-folder-btn")
        folderFallbackInput = $("folder-fallback")
        folderInfo = $("folder-info")

        textInput = $("text")
        colorInput = $("color")
        alphaInput = $("alpha")
        angleInput = $("angle")
        spaceInput = $("space")
        sizeInput = $("size")

        autoRefreshInput = $("auto-refresh")
        refreshBtn = $("refresh")
        batchNav = $("batch-nav")
        prevImgBtn = $("prev-img")
        nextImgBtn = $("next-img")
        previewIndexSpan = $("preview-index")

        batchExportBtn = $("batch-export-btn")
        singleDownloadBtn = $("single-download-btn")
        statusBox = $("status-box")
        progressWrap = $("progress-wrap")
        progressBar = $("progress-bar")
        graphContainer = $("graph")

        # 状态管理：支持单图模式与文件夹列表模式
        imageFiles = []       # 存放 File 对象数组
        currentIndex = 0
        currentImage = null
        currentFileName = "watermarked"

        canvas = document.createElement("canvas")
        ctx = canvas.getContext("2d")
        graphContainer.appendChild(canvas)

        setStatus = (msg, percent = null) ->
            statusBox.firstChild.textContent = msg
            if percent?
                progressWrap.style.display = "block"
                progressBar.style.width = "#{percent}%"
            else
                progressWrap.style.display = "none"

        updateBadges = ->
            $("color-val").textContent = colorInput.value.toUpperCase()
            $("alpha-val").textContent = parseFloat(alphaInput.value).toFixed(2)
            $("angle-val").textContent = "#{angleInput.value}°"
            $("space-val").textContent = parseFloat(spaceInput.value).toFixed(1)
            $("size-val").textContent = "#{parseFloat(sizeInput.value).toFixed(2)}x"

        hexToRgba = (hex, alpha) ->
            clean = hex.replace("#", "")
            if clean.length is 3
                clean = clean.split("").map((ch) -> ch + ch).join("")
            r = parseInt(clean.slice(0, 2), 16)
            g = parseInt(clean.slice(2, 4), 16)
            b = parseInt(clean.slice(4, 6), 16)
            "rgba(#{r}, #{g}, #{b}, #{alpha})"

        # 核心绘图函数：将 img 加上当前水印参数渲染到指定 targetCanvas
        drawWatermarkedImage = (img, targetCanvas) ->
            width = img.naturalWidth or img.width
            height = img.naturalHeight or img.height
            return if width is 0 or height is 0

            targetCanvas.width = width
            targetCanvas.height = height
            tctx = targetCanvas.getContext("2d")

            tctx.clearRect(0, 0, width, height)
            tctx.drawImage(img, 0, 0, width, height)

            wmText = textInput.value.trim()
            return unless wmText.length > 0

            alpha = parseFloat(alphaInput.value)
            angleDeg = parseFloat(angleInput.value)
            spaceFactor = parseFloat(spaceInput.value)
            sizeFactor = parseFloat(sizeInput.value)

            baseFontSize = Math.max(14, Math.round(Math.min(width, height) * 0.04 * sizeFactor))
            tctx.font = "bold #{baseFontSize}px 'Microsoft YaHei', sans-serif"
            tctx.fillStyle = hexToRgba(colorInput.value, alpha)
            tctx.textAlign = "center"
            tctx.textBaseline = "middle"

            metrics = tctx.measureText(wmText)
            textWidth = Math.max(metrics.width, baseFontSize * 2)
            stepX = Math.max(60, textWidth + baseFontSize * spaceFactor * 0.6)
            stepY = Math.max(50, baseFontSize * (1.8 + spaceFactor * 0.65))

            diagonal = Math.sqrt(width * width + height * height)
            angleRad = angleDeg * Math.PI / 180

            tctx.save()
            tctx.translate(width / 2, height / 2)
            tctx.rotate(angleRad)

            y = -diagonal
            while y <= diagonal
                x = -diagonal
                while x <= diagonal
                    tctx.fillText(wmText, x, y)
                    x += stepX
                y += stepY

            tctx.restore()

        renderPreview = ->
            updateBadges()
            return unless currentImage
            drawWatermarkedImage(currentImage, canvas)

        loadImageFromFile = (file) ->
            new Promise (resolve, reject) ->
                url = URL.createObjectURL(file)
                img = new Image()
                img.onload = ->
                    URL.revokeObjectURL(url)
                    resolve(img)
                img.onerror = (err) ->
                    URL.revokeObjectURL(url)
                    reject(err)
                img.src = url

        showFileAtIndex = (idx) ->
            return if imageFiles.length is 0
            currentIndex = (idx + imageFiles.length) % imageFiles.length
            file = imageFiles[currentIndex]
            currentFileName = file.name.replace(/\.[^/.]+$/, "") or "watermarked"

            if imageFiles.length > 1
                batchNav.style.display = "inline-flex"
                previewIndexSpan.textContent = "#{currentIndex + 1} / #{imageFiles.length} (#{file.name})"
            else
                batchNav.style.display = "none"

            img = await loadImageFromFile(file)
            currentImage = img
            singleDownloadBtn.disabled = false
            syncRefreshButtonState()
            renderPreview()

        syncRefreshButtonState = ->
            refreshBtn.disabled = not currentImage or autoRefreshInput.checked

        triggerRefreshIfNeeded = (force = false) ->
            updateBadges()
            return unless currentImage
            if force or autoRefreshInput.checked
                renderPreview()

        # 单图选择
        imageInput.addEventListener "change", (e) ->
            file = e.target.files and e.target.files[0]
            return unless file
            imageFiles = [file]
            folderInfo.textContent = "当前为单张图片模式"
            batchExportBtn.disabled = true
            setStatus("已加载单张图片：#{file.name}，拖动进度条可实时预览水印。")
            showFileAtIndex(0)

        # 读取选中的文件夹文件列表
        handleFolderFiles = (filesList, folderName = "已选文件夹") ->
            valid = Array.from(filesList)
                .filter((f) -> IMAGE_EXT_RE.test(f.name))
                .sort((a, b) -> a.name.localeCompare(b.name, "zh-CN"))

            if valid.length is 0
                setStatus("所选文件夹中未找到支持的常见图片格式（JPG/PNG/WebP/BMP）。")
                return

            imageFiles = valid
            imageInput.value = ""
            folderInfo.textContent = "#{folderName}（共 #{valid.length} 张图片）"
            batchExportBtn.disabled = false
            setStatus("已载入文件夹「#{folderName}」共 #{valid.length} 张图片。拖动进度条实时调整效果，确认后点击“批量打码并全部另存到新文件夹”。")
            showFileAtIndex(0)

        # 优先调用现代浏览器文件夹选择器，兼容性回退至 webkitdirectory
        pickFolderBtn.addEventListener "click", ->
            if window.showDirectoryPicker
                try
                    dirHandle = await window.showDirectoryPicker(mode: "read")
                    collected = []
                    for await [name, entry] from dirHandle.entries()
                        if entry.kind is "file" and IMAGE_EXT_RE.test(name)
                            file = await entry.getFile()
                            collected.push(file)
                    handleFolderFiles(collected, dirHandle.name)
                catch err
                    return if err.name is "AbortError"
                    folderFallbackInput.click()
            else
                folderFallbackInput.click()

        folderFallbackInput.addEventListener "change", (e) ->
            files = e.target.files
            return unless files and files.length > 0
            firstPath = files[0].webkitRelativePath or ""
            folderName = firstPath.split("/")[0] or "已选文件夹"
            handleFolderFiles(files, folderName)

        prevImgBtn.addEventListener "click", ->
            showFileAtIndex(currentIndex - 1)

        nextImgBtn.addEventListener "click", ->
            showFileAtIndex(currentIndex + 1)

        # 所有进度条与输入框实时监听
        for ctrl in [textInput, colorInput, alphaInput, angleInput, spaceInput, sizeInput]
            ctrl.addEventListener "input", -> triggerRefreshIfNeeded(false)
            ctrl.addEventListener "change", -> triggerRefreshIfNeeded(false)

        autoRefreshInput.addEventListener "change", ->
            syncRefreshButtonState()
            triggerRefreshIfNeeded(true)

        refreshBtn.addEventListener "click", ->
            renderPreview()

        # 下载单张当前预览图
        downloadCurrentPreview = ->
            return unless currentImage
            renderPreview()
            link = document.createElement("a")
            link.download = "#{currentFileName}_水印.png"
            link.href = canvas.toDataURL("image/png")
            document.body.appendChild(link)
            link.click()
            document.body.removeChild(link)

        canvas.addEventListener "click", downloadCurrentPreview
        singleDownloadBtn.addEventListener "click", downloadCurrentPreview

        # 核心功能：逐张打码并全部另存到新的文件夹
        canvasToBlob = (targetCanvas, mimeType = "image/png", quality = 0.95) ->
            new Promise (resolve) ->
                targetCanvas.toBlob ((blob) -> resolve(blob)), mimeType, quality

        batchExportBtn.addEventListener "click", ->
            return if imageFiles.length is 0

            unless window.showDirectoryPicker
                alert("当前浏览器不支持直接写入新文件夹，请使用 Windows 10 自带的 Microsoft Edge 或最新版 Chrome 浏览器打开本页面。")
                return

            try
                # 让用户选择或新建目标输出文件夹
                outDirHandle = await window.showDirectoryPicker(mode: "readwrite")
                batchExportBtn.disabled = true
                offscreenCanvas = document.createElement("canvas")

                total = imageFiles.length
                for file, i in imageFiles
                    setStatus("正在处理第 #{i + 1} / #{total} 张：#{file.name} ...", Math.round(((i + 1) / total) * 100))
                    img = await loadImageFromFile(file)
                    drawWatermarkedImage(img, offscreenCanvas)

                    extMatch = file.name.match(/\.[^/.]+$/)
                    origExt = if extMatch then extMatch[0].toLowerCase() else ".png"
                    isJpeg = origExt in [".jpg", ".jpeg"]
                    outExt = if isJpeg then ".jpg" else ".png"
                    mimeType = if isJpeg then "image/jpeg" else "image/png"
                    stem = file.name.replace(/\.[^/.]+$/, "")
                    outFileName = "#{stem}_水印#{outExt}"

                    blob = await canvasToBlob(offscreenCanvas, mimeType, 0.95)
                    fileHandle = await outDirHandle.getFileHandle(outFileName, create: true)
                    writable = await fileHandle.createWritable()
                    await writable.write(blob)
                    await writable.close()

                setStatus("全部完成！共 #{total} 张图片已逐张打码并保存至新文件夹「#{outDirHandle.name}」。", 100)
            catch err
                if err.name is "AbortError"
                    setStatus("已取消选择保存文件夹。")
                else
                    setStatus("批量保存出错：#{err.message}")
            finally
                batchExportBtn.disabled = false

        resetToDefault = ->
            imageFiles = []
            currentIndex = 0
            currentImage = null
            currentFileName = "watermarked"

            imageInput.value = ""
            folderFallbackInput.value = ""
            folderInfo.textContent = "未选择文件夹"
            batchNav.style.display = "none"
            batchExportBtn.disabled = true
            singleDownloadBtn.disabled = true

            textInput.value = DEFAULTS.text
            colorInput.value = DEFAULTS.color
            alphaInput.value = DEFAULTS.alpha
            angleInput.value = DEFAULTS.angle
            spaceInput.value = DEFAULTS.space
            sizeInput.value = DEFAULTS.size
            autoRefreshInput.checked = DEFAULTS.autoRefresh
            refreshBtn.disabled = true

            canvas.width = 620
            canvas.height = 240
            ctx.clearRect(0, 0, canvas.width, canvas.height)
            ctx.font = "15px 'Microsoft YaHei', sans-serif"
            ctx.fillStyle = "#888888"
            ctx.textAlign = "center"
            ctx.textBaseline = "middle"
            ctx.fillText("请选择单张图片或图片文件夹，水印效果将在此实时显示", canvas.width / 2, canvas.height / 2)
            updateBadges()
            setStatus("状态：请选择单张图片或图片文件夹。拖动任意进度条时，下方预览图会实时更新水印。")

        window.addEventListener "pageshow", resetToDefault
        window.addEventListener "DOMContentLoaded", resetToDefault
    </script>
</body>
</html>

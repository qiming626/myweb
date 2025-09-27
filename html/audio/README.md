# 音频文件说明

## 📁 音频文件放置位置

请将您的音频文件放在这个 `audio` 文件夹中。

## 🎵 支持的音频格式

### 推荐格式（按优先级排序）：
1. **MP3** - 最广泛支持，文件小
   - 文件名：`background.mp3`
   - 格式：MPEG-1 Audio Layer 3
   - 优点：兼容性最好，文件小

2. **OGG** - 开源格式，质量好
   - 文件名：`background.ogg`
   - 格式：Ogg Vorbis
   - 优点：开源，音质好

3. **WAV** - 无损音质
   - 文件名：`background.wav`
   - 格式：Waveform Audio File Format
   - 优点：无损音质
   - 缺点：文件大

## 📝 文件命名规则

请将您的音频文件重命名为以下名称之一：
- `background.mp3` (推荐)
- `background.ogg`
- `background.wav`

## 🎛️ 音频设置建议

### 音频参数：
- **采样率**：44.1kHz 或 48kHz
- **比特率**：128kbps - 320kbps
- **声道**：立体声 (Stereo)
- **时长**：建议 2-5 分钟（循环播放）

### 文件大小建议：
- MP3：1-5MB
- OGG：1-5MB  
- WAV：10-50MB

## 🔧 如何添加音频文件

1. **准备音频文件**
   - 使用音频编辑软件（如 Audacity、Adobe Audition）
   - 调整音量，避免过大或过小
   - 添加淡入淡出效果（可选）

2. **转换格式**
   - 使用在线转换工具或软件
   - 推荐：https://convertio.co/zh/
   - 或使用 FFmpeg 命令行工具

3. **放置文件**
   - 将转换好的文件放入 `audio` 文件夹
   - 重命名为 `background.mp3`

## 🎵 免费音频资源

### 背景音乐网站：
- **Freesound** - https://freesound.org/
- **Zapsplat** - https://www.zapsplat.com/
- **YouTube Audio Library** - https://www.youtube.com/audiolibrary/music
- **Pixabay Music** - https://pixabay.com/music/

### 音乐类型建议：
- 轻音乐
- 环境音乐
- 电子音乐
- 古典音乐
- 爵士乐

## ⚠️ 注意事项

1. **版权问题**：确保使用的音频文件有合法使用权
2. **文件大小**：避免过大的文件影响加载速度
3. **浏览器兼容性**：建议同时提供 MP3 和 OGG 格式
4. **用户体验**：提供音频控制按钮，让用户可以选择播放/暂停

## 🚀 测试音频

添加音频文件后，请：
1. 打开网页
2. 点击页面任意位置（触发音频播放）
3. 使用右下角的音频控制按钮测试播放/暂停功能
4. 检查音频是否正常循环播放

## 📞 技术支持

如果遇到音频播放问题：
1. 检查文件路径是否正确
2. 确认文件格式是否支持
3. 查看浏览器控制台是否有错误信息
4. 尝试使用不同的音频文件进行测试

# VideoFast 视频生成管线

输入文章标题，3分钟自动生成口播视频。

## 架构

```
用户下单 → CF Worker → KV队列 → Flask渲染 → Remotion出片 → Gmail通知
```

## 快速启动

```bash
cd video/pipeline
pip install -r requirements.txt
python video_pipeline.py "标题" --auto
```

## 功能

- 8种视频钩子（反常识/数字冲击/故事开场等）
- 10套视觉主题（午夜银河/深海/日落大道等）
- 自动TTS配音
- 自动封面+背景素材生成

> 完整版含Flask服务+队列系统，详见 `pipeline/`

# Titanztv AMP AI Templates

![Titanztv AI](https://img.shields.io/badge/Titanztv-AI%20Servers-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-CubeCoders%20AMP-orange)

**Professional AI infrastructure management templates by Titanztv**

Manage powerful AI services (LLM text generation, Stable Diffusion image generation, ComfyUI workflows) using CubeCoders AMP - the same platform that manages game servers.

---

## 🚀 Available Templates

### Titanztv TextGen AI
- **LLM inference** powered by Oobabooga Text Generation WebUI
- **API endpoint** for application integration
- **Multi-model support** (GGUF, GPTQ, AWQ, etc.)
- **Ports:** 7860 (Web UI) | 5000 (API)

### Titanztv ImageGen AI
- **Stable Diffusion** image generation (AUTOMATIC1111)
- **GPU optimized** with xformers support
- **Extensions support** (ControlNet, Deforum, etc.)
- **Port:** 7860

### Titanztv ComfyUI Studio
- **Node-based** workflow generation
- **Advanced** image processing pipelines
- **Custom node** support
- **Port:** 8188

---

## 📦 Installation

### Prerequisites
- **CubeCoders AMP** installed ([Get AMP](https://cubecoders.com/AMP))
- **Linux server** (Ubuntu 22.04+ recommended)
- **NVIDIA GPU** with 8GB+ VRAM (for ImageGen/ComfyUI)
- **Python 3.10+**

### Quick Setup

**1. Download Templates**
```bash
cd /opt/cubecoders/amp/
git clone https://github.com/Titanztv/amp-ai-templates.git
cp amp-ai-templates/GenericModuleTemplates/* GenericModuleTemplates/
```

**2. Refresh AMP Configuration**
```bash
./ampinstmgr refreshconfig
```

**3. Create Instance**
- Open AMP web interface
- Click "Create Instance"
- Select "Titanztv TextGen AI" (or desired template)
- Configure settings and start

---

## ⚙️ Configuration

### TextGen AI - Custom Model Loading
Edit instance command-line variables:
```
MODEL_NAME=TheBloke/Llama-2-13B-GGUF
```

Supported model formats:
- GGUF (llama.cpp)
- GPTQ (ExLlama)
- AWQ
- Transformers

### ImageGen AI - GPU Optimization
Adjust command line arguments based on VRAM:

| VRAM | Recommended Args |
|------|------------------|
| 12GB+ | `--xformers` |
| 8GB | `--xformers --medvram` |
| 6GB | `--xformers --medvram --opt-split-attention` |
| 4GB | `--lowvram --opt-split-attention` |

### ComfyUI - Custom Nodes
Install custom nodes after first launch:
```bash
cd TitanztvComfyUI/ComfyUI/custom_nodes/
git clone https://github.com/ltdrdata/ComfyUI-Manager.git
```

---

## 🔧 Systemd Service (Optional)

For auto-start on boot:

```bash
# Copy service file
sudo cp systemd/titanztv-ai.service /etc/systemd/system/

# Edit user/group if needed
sudo nano /etc/systemd/system/titanztv-ai.service

# Enable service
sudo systemctl enable titanztv-ai.service
sudo systemctl start titanztv-ai.service
```

---

## 📊 Port Reference

| Service | Web UI | API | Admin |
|---------|--------|-----|-------|
| TextGen AI | 7860 | 5000 | N/A |
| ImageGen AI | 7860 | 7860 | N/A |
| ComfyUI | 8188 | 8188 | N/A |

**Note:** Ports can be customized in instance settings.

---

## 🛠️ Troubleshooting

### Service Won't Start
1. Check logs: `/opt/cubecoders/amp/logs/`
2. Verify Python installation: `python3 --version`
3. Check GPU drivers: `nvidia-smi`

### Out of Memory Errors
- **TextGen:** Reduce context length or use smaller model
- **ImageGen:** Add `--medvram` or `--lowvram` flags
- **ComfyUI:** Reduce batch size in workflows

### Can't Access Web UI
- Check firewall rules: `sudo ufw status`
- Verify AMP firewall config: `ampinstmgr updatefirewall amp`
- Check if port is listening: `netstat -tlnp | grep 7860`

---

## 🌐 Reverse Proxy Setup (Optional)

### Nginx Configuration
```nginx
server {
    listen 80;
    server_name ai.titanztv.com;
    
    location / {
        proxy_pass http://localhost:7860;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

Add SSL with Let's Encrypt:
```bash
sudo certbot --nginx -d ai.titanztv.com
```

---

## 📚 Resources

### Official Documentation
- [Oobabooga Docs](https://github.com/oobabooga/text-generation-webui/wiki)
- [Stable Diffusion Wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki)
- [ComfyUI Examples](https://comfyanonymous.github.io/ComfyUI_examples/)

### Community
- **Issues:** [Report bugs here](https://github.com/Titanztv/amp-ai-templates/issues)
- **Discussions:** [GitHub Discussions](https://github.com/Titanztv/amp-ai-templates/discussions)
- **Discord:** [Titanztv Community](https://discord.gg/titanztv) *(add your link)*

---

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create feature branch (`git checkout -b feature/new-template`)
3. Commit changes (`git commit -am 'Add new template'`)
4. Push to branch (`git push origin feature/new-template`)
5. Create Pull Request

---

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details.

**Created by Titanztv** | Powered by CubeCoders AMP

---

## ⭐ Support This Project

If these templates helped you, consider:
- Starring this repository
- Sharing with the community
- [Supporting on Patreon](https://patreon.com/titanztv) *(add your link)*
- Contributing improvements

---

## 🔗 Links

- [CubeCoders AMP](https://cubecoders.com/AMP)
- [Titanztv Website](https://titanztv.com) *(add your site)*
- [Report Issues](https://github.com/Titanztv/amp-ai-templates/issues)

**Last Updated:** January 2026

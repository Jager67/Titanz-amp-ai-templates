# Testing Your Templates

## Quick Test on Linux Server

### 1. Install AMP (if not already installed)
```bash
bash <(wget -qO- getamp.sh)
```

### 2. Copy Templates to AMP
```bash
# Download your templates
cd /tmp
git clone https://github.com/Titanztv/amp-ai-templates.git

# Copy to AMP directory
sudo cp amp-ai-templates/GenericModuleTemplates/* /opt/cubecoders/amp/GenericModuleTemplates/

# Refresh AMP configuration
sudo -u amp /opt/cubecoders/amp/ampinstmgr refreshconfig
```

### 3. Create Test Instance
1. Open AMP web interface: `http://your-server-ip:8080`
2. Navigate to **Instances** → **Create Instance**
3. Select **Generic** module
4. Choose **Titanztv TextGen AI** from dropdown
5. Click **Create**

### 4. Expected Results

**✅ Success indicators:**
- Template appears in dropdown list
- Instance creates without errors
- Files show in instance directory

**⚠️ Expected warnings:**
- "Update failed" - Normal (needs Python dependencies installed first)
- "Application won't start" - Normal (needs manual setup)

---

## Manual Setup Required After Testing

These templates **clone the repositories** but don't install dependencies automatically.

### For TextGen AI:
```bash
cd /path/to/instance/text-generation-webui
./start_linux.sh  # First run installs dependencies
```

### For Stable Diffusion:
```bash
cd /path/to/instance/stable-diffusion-webui
./webui.sh  # First run installs dependencies
```

### For ComfyUI:
```bash
cd /path/to/instance/ComfyUI
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## Known Limitations

### What Works:
- ✅ Template appears in AMP
- ✅ Creates instance directories
- ✅ Clones GitHub repositories
- ✅ Start/Stop/Restart controls
- ✅ Console output viewing

### What Doesn't Work Automatically:
- ❌ Dependency installation (Python, PyTorch, CUDA)
- ❌ Model downloads (5GB-20GB per model)
- ❌ GPU driver setup
- ❌ First-time configuration

---

## Testing Checklist

- [ ] Template appears in AMP instance creation dropdown
- [ ] Instance creates without fatal errors
- [ ] Repository gets cloned to correct directory
- [ ] AMP shows proper application name (Titanztv TextGen AI)
- [ ] Port 7860 is reserved in AMP firewall
- [ ] Console displays repository clone output
- [ ] Manual start script works after dependencies installed

---

## Troubleshooting

### Template doesn't appear in AMP
```bash
# Check file exists
ls -la /opt/cubecoders/amp/GenericModuleTemplates/TitanztvTextGenAI

# Check file permissions
sudo chown amp:amp /opt/cubecoders/amp/GenericModuleTemplates/Titanztv*

# Refresh config
sudo -u amp /opt/cubecoders/amp/ampinstmgr refreshconfig

# Restart AMP
sudo systemctl restart amp
```

### "GIT update source not found"
Install git:
```bash
sudo apt install git -y  # Ubuntu/Debian
sudo yum install git -y  # CentOS/RHEL
```

### Instance won't start
**This is expected!** The template only clones the repo. You must manually:
1. Navigate to instance directory
2. Run the install script (./start_linux.sh)
3. Download models
4. Then AMP can start/stop it

---

## Reporting Issues

If you find bugs, report them at:
https://github.com/Titanztv/amp-ai-templates/issues

**Include:**
- AMP version (`ampinstmgr version`)
- Operating system
- Full error message from AMP console
- Output of: `ls -la /opt/cubecoders/amp/GenericModuleTemplates/`

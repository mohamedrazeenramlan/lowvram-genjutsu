<img width="1240" height="290" alt="image" src="https://github.com/user-attachments/assets/855cbc04-560d-4282-837e-5701e94a375d" /># lowvram-genjutsu
Got tired of buying tokens in Video generation or you don't have budget to continuously using Genjutsu. I you need to have a laptop with RTX 3060 and above min 6 gb Vram. Follow these repository and dont forget to support!.


# LowVRAM Genjutsu – Character Replacement Video Generation for Low-End GPUs

A practical, fully local setup to run **Genjutsu-style** (Viggle / MiniMax-H3 based) character replacement and motion transfer on **low VRAM GPUs** (6GB – 12GB).

This repository focuses on making high-quality video character swap possible on consumer laptops and budget desktops.

---

## Features

- Character replacement (Swap mode)
- Motion transfer from driving video
- Optimized for **6GB – 12GB VRAM**
- Uses quantized MiniMax-H3 + Viggle LoRAs
- 4-step generation (fast for the model size)
- Keeps original audio from driving video
- Fully offline after model download

---

## Hardware Requirements

| Component       | Minimum          | Recommended       |
|-----------------|------------------|-------------------|
| GPU VRAM        | 6 GB             | 8 – 12 GB         |
| System RAM      | 16 GB            | 32 GB             |
| Storage         | 60 GB free       | 100 GB+ SSD        |
| OS              | Windows 10/11 or Linux | Linux preferred |

**Tested on:** RTX 3060 Laptop 6GB + 16GB RAM

Phase 1 — Install ComfyUI

Go to the official ComfyUI releases page:

[github.com/comfyanonymous/ComfyUI/releases](https://github.com/comfyanonymous/ComfyUI/releases)

Download the latest Windows portable NVIDIA version:
Look for the file named :

ComfyUI_windows_portable_nvidia.7z


Extract the .7z file using 7-Zip

Extract it to a simple path, for example:

C:\ComfyUI

(Avoid long paths or folders with spaces/special characters).
(Try to locate to a disk that has atleast have 100GB of free memory)

Inside the extracted folder you should see:

run_nvidia_gpu.bat

Run run_nvidia_gpu.bat.

A command window will open and start loading. Wait until you see a line like:
To see the GUI go to: http://127.0.0.1:8188

Open your browser and go to:
[127.0.0.1](http://127.0.0.1:8188/)


Phase 2 — Install Manager + Required Custom Nodes
We will install ComfyUI Manager first (makes everything easier), then the Viggle Animate nodes.

Step 1: Install ComfyUI Manager

Close ComfyUI completely (close the browser tab and the black command window).

Open File Explorer and go to your ComfyUI folder 

Go inside the folder:

ComfyUI\custom_nodes

In the address bar of File Explorer, type cmd and press Enter.

Command window will open in that folder.

Paste this command and press Enter:


git clone https://github.com/ltdrdata/ComfyUI-Manager.git


Wait until it finishes.
Close the command window.

Start ComfyUI again by double-clicking run_nvidia_gpu.bat.

Once the interface loads in the browser, look at the Top. You should now see a new button called Manager.

<img width="1888" height="856" alt="image" src="https://github.com/user-attachments/assets/8ba53c09-691e-4b5e-b368-b24a096ac0a9" />

Step 2: Install the Viggle Animate nodes

Click the Manager button.

Click Install Custom Nodes.

In the search box, type:

Viggle-Animate-H3

Find  ComfyUI-Viggle-Animate-H3 (by Saganaki22)  and click Install.

After it installs, click Restart (or close ComfyUI and start it again with run_nvidia_gpu.bat)

IF you find any don't panic! 
If Manager doesn't show it, we can install it manually:

Close ComfyUI completely.
Open File Explorer 

→ ComfyUI\custom_nodes

In the address bar type cmd and press Enter.

Paste this command and press Enter:

git clone https://github.com/Saganaki22/ComfyUI-Viggle-Animate-H3.git

Wait until it finishes.
Start ComfyUI again with run_nvidia_gpu.bat.


Phase 3 — Download the models.
These models are large, so make sure you have at least 35–40 GB free on the drive where ComfyUI is installed.
Step 1: Open the models folder

Go to your ComfyUI folder.
Open this path:

ComfyUI\models\checkpoints


Step 2: Download the recommended model for 6 GB VRAM

We will use the INT8 pruned version (best balance for RTX 3060 6GB).
Download this file:

→   minimax_h3_ref2va_viggle_pruned_int8_convrot.safetensors


Download Link: https://huggingface.co/Kijai/Viggle_models/resolve/main/minimax_h3_ref2va_viggle_pruned_int8_convrot.safetensors

Once finished, move the downloaded .safetensors file into the folder:

ComfyUI\models\checkpoints

At This Point you see a lot of missing files shown in side panel download the missing file. You probably see this two missing "z_image_turbo_bf16.safetensors"
and "qwen_3_4b.safetensors"   instead of Live LLM we are using frozen encoder to reduce our pcs workload.

So put the "z_image_turbo_bf16.safetensors" in 

ComfyUI\models\diffusion_models

and put "qwen_3_4b.safetensors"  in 

ComfyUI\models\clip

Get a working Viggle workflow
You need a ready-made workflow file (.json).


Go to this page:
[github.com/Saganaki22/ComfyUI-Viggle-Animate-H3](https://github.com/Saganaki22/ComfyUI-Viggle-Animate-H3)

Look for a file called:

viggle_v3_animate_h3_Chunked.json

(from the example_workflows folder)


Load the workflow in ComfyUI

Open ComfyUI in your browser.
Drag and drop the .json workflow file directly onto the ComfyUI canvas.

After loading, you will see many nodes connected together.

Fix the model path
Look for the node that loads the Viggle model (usually called Load Diffusion Model).

<img width="1240" height="290" alt="image" src="https://github.com/user-attachments/assets/09d9fab9-95a6-4346-8c54-8879eba7e12d" />


Click the dropdown in that node.
Select the Viggle model you already put in the checkpoints folder.

Another Shock Boom! You need to download some missing files! Remember patience is the key!

go to :

[huggingface.co/drbaph/Viggle-Animate-ComfyUI](https://huggingface.co/drbaph/Viggle-Animate-ComfyUI)

go to the files and versions. 

find

minimax_h3_ref2va_viggle_pruned_int8_convrot.safetensors  

viggle_animate_dmd_lora_r64.safetensors

fixed_embed_fwd_anyframe.safetensors

minimax_h3_video_vae_int8_convrot.safetensors ( https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/vae )

download them
put them in 

ComfyUI\models\diffusion_models

ComfyUI\models\loras

ComfyUI\models\text_cond

ComfyUI\models\vae

respectively

Restart ComfyUI

Close ComfyUI completely.

Run 

run_nvidia_gpu.bat 

again.

Wait until it fully loads.

It will show some missing several important custom node packs. We need to install them.

after installing them you might missing or dont have link for "taeh3.safetensors"

go to 
 
https://huggingface.co/Kijai/MiniMax-H3-TAE/tree/main/vae_approx

find it and download it. 

put it in:

ComfyUI\models\vae_approx


 Congrats ! Finally we reached the end

Now we do the first test generation.

First Test Run (Low VRAM settings)
1. Prepare your inputs
You need two things:

Driving video → The video that has the motion/camera you want (example: a person dancing or walking)
Reference image → A clear photo of the character you want to put into the video (face + body preferably)

Put both files in:

TextComfyUI\input

Upload your ref video on Load Video Node 

Upload Your ref character photo on Load Image node


In Load Video Node set the following values in the parameter


custom_width 640 or 512
frame_load_cap  49 or 33 (Very important! Start with short video (1–2 seconds))
skip_first_frames 0 or keep 21
Optionalforce_rate 24 
select_every_nth 1 


<img width="307" height="400" alt="image" src="https://github.com/user-attachments/assets/2a8cf0b2-bcd7-4b1b-bcf8-175b08eb62f4" />


Run it ! (CRTL + ENTER)

Be patient It Takes some time but you will see results and by doing some setting adjustment you will get higher quality Video.


 Thank Y0u!!!

Credits & License

Base Model: MiniMax-H3 (MiniMax Community License)
Character Swap Adaptation: Viggle-Animate community work
ComfyUI: Comfy Anonymous & contributors
This repository: MIT License (for the workflows and documentation only)

Disclaimer
This project is for educational and research purposes.

Always respect the original model licenses and do not use generated content for commercial purposes without checking the upstream licenses.







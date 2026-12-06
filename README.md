<div align="center">

<img src="docs/relay-hero.svg" alt="Terminal window titled gpu-relay replaying a session: gpu-relay friends, then gpu-relay send asks ravi, who accepts, the project uploads, epochs stream back and result files are saved" width="100%">

[![Python](https://img.shields.io/badge/python-3.9%2B-50fa7b?style=flat-square&labelColor=282a36)](gpu_relay.py)
[![Dependencies](https://img.shields.io/badge/dependencies-none-8be9fd?style=flat-square&labelColor=282a36)](gpu_relay.py)
[![Platforms](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-ff79c6?style=flat-square&labelColor=282a36)](#-1-install)
[![License](https://img.shields.io/github/license/chananagarv95-netizen/gpu-relay?style=flat-square&color=f1fa8c&labelColor=282a36)](LICENSE)

</div>

## $ gpu-relay --about

**Why it exists:** a laptop that is too weak to train models, a free GPU quota that ran out, and a friend whose gaming laptop sits idle. Nothing runs unless the owner says yes.

<img src="docs/relay-flow.svg" alt="Flow: 1 ask a friend who presses Enter, 2 upload the project, 3 output streams back live, 4 result files come back" width="100%">

<details>
<summary>$ same flow as a sequence diagram</summary>

```mermaid
sequenceDiagram
  autonumber
  participant Y as You
  participant F as Friend with a GPU
  Y->>F: gpu-relay send ./project "python train.py"
  Note over F: Sees who asked and the exact command
  F-->>Y: Presses Enter (no answer in 3 min = no)
  Y->>F: Uploads the project folder
  F->>F: Runs it on their GPU
  F-->>Y: Streams the output live
  F-->>Y: Sends result files back
```

</details>

---

**Run your project on a friend's GPU laptop, or on a whole computer lab.** Keep a list of friends. When you send a job, every friend who is online and free gets a request on their screen. **The first to press Enter runs it**, and the request disappears for everyone else. Training output streams to you live. When it finishes, that friend presses Enter again and the result files land in your project folder.

| `$ gpu-relay --at-a-glance` | |
|---|---|
| **What it is** | A one-file command-line tool that sends your project to a friend's GPU laptop (or a lab PC), runs it there and brings the results back. |
| **Who it is for** | Anyone with a laptop too weak to train models and a friend (or a lab) with a spare GPU. |
| **You need** | Python 3.9+ and [Tailscale](https://tailscale.com) (a free private network between laptops). Nothing else for sending; a GPU friend also installs PyTorch. |
| **Platforms** | Windows, macOS and Linux, for both sending and sharing a GPU. |
| **Lab mode** | On PCs you have permission to use, jobs run automatically in the background, many at once, with a live dashboard. See [section 5](#-5-lab-pcs-automatic-mode). |
| **Size** | One Python file, no dependencies beyond Python itself. |

> [!IMPORTANT]
> **Safety, by design.**
> - Nothing runs without the owner pressing Enter.
> - Unanswered requests count as "no" after 3 minutes.
> - Only people with your token can send you requests.

A real session looks like this (long lines are wrapped here for reading):

```text
> gpu-relay friends
  ravi    online    Windows, NVIDIA GeForce RTX 3050 Laptop GPU, 4096 MiB
  aman    busy      Windows, NVIDIA GeForce RTX 4060 Laptop GPU, 8192 MiB
  kunal   offline   kunal-laptop

> gpu-relay send ./my-project "python train.py --epochs 10"
  aman: busy
  kunal: offline
Asking ravi to run "python train.py --epochs 10" on my-project (12.4 MB)...
ravi accepted. Uploading and running on
  NVIDIA GeForce RTX 3050 Laptop GPU, 4096 MiB...
epoch 1 loss 0.91
...
Job 20261101-231500-ab12 on ravi exited with code 0.
  3 result file(s) saved to
  my-project/relay-results/20261101-231500-ab12
```

---

## $ 1. Install

Pick the section for your computer. **Senders** only need steps A, B and C. **Friends sharing a GPU** also need step D.

<details open>
<summary><b>Windows (Command Prompt)</b></summary>

#### $ step A: Python 3.12 and Tailscale

Installs Python and Tailscale (the free private network that connects the laptops across any Wi-Fi).
```bat
winget install -e --id Python.Python.3.12
winget install -e --id Tailscale.Tailscale
```
Close and reopen Command Prompt afterwards. Open Tailscale from the Start menu and sign in.

#### $ step B: update pip

pip is Python's installer; this makes sure it is current.
```bat
py -m pip install --upgrade pip
```

#### $ step C: install gpu-relay

Installs straight from GitHub; the same command updates it later. The `^` at the end of a line means "the command continues on the next line".
```bat
py -m pip install --upgrade ^
  https://github.com/chananagarv95-netizen/gpu-relay/archive/refs/heads/main.zip
```
Check it worked: `gpu-relay --version` prints a version number.

#### $ step D: only if you share an NVIDIA GPU

1. Update the graphics driver with the **NVIDIA App** (nvidia.com/en-us/software/nvidia-app) or from nvidia.com/drivers, then restart.
2. Check the GPU is visible:
   ```bat
   nvidia-smi
   ```
3. Install PyTorch (the machine-learning library) with CUDA (NVIDIA's GPU support):
   ```bat
   py -m pip install torch torchvision torchaudio ^
     --index-url https://download.pytorch.org/whl/cu126
   ```
4. Check PyTorch can use the GPU. It should print `True` and the GPU name:
   ```bat
   py -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
   ```
5. Install what your friends' projects use, for example:
   ```bat
   py -m pip install numpy pandas scikit-learn matplotlib tqdm
   ```

> [!TIP]
> If `cu126` fails, get the current command from pytorch.org/get-started/locally (Windows → Pip → CUDA).

</details>

<details open>
<summary><b>macOS (Terminal)</b></summary>

#### $ step A: Homebrew, Python 3.12 and Tailscale

Homebrew is the Mac package installer. Skip the first command if `brew` already works.
```bash
/bin/bash -c "$(curl -fsSL \
  https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install python@3.12
brew install --cask tailscale-app
```
Open Tailscale from Applications and sign in.

#### $ step B: a private Python environment for gpu-relay

macOS blocks installing into Homebrew's Python directly, so gpu-relay gets its own environment (a "venv").
```bash
python3.12 -m venv ~/.gpu-relay/venv
source ~/.gpu-relay/venv/bin/activate
pip install --upgrade pip
echo 'source ~/.gpu-relay/venv/bin/activate' >> ~/.zshrc
```
The last line makes every new Terminal window use this environment.

#### $ step C: install gpu-relay

Installs straight from GitHub; the same command updates it later. The `\` at the end of a line means "the command continues on the next line".
```bash
pip install --upgrade \
  https://github.com/chananagarv95-netizen/gpu-relay/archive/refs/heads/main.zip
```
Check it worked: `gpu-relay --version` prints a version number.

#### $ step D: only if you share your Mac's GPU

Apple Silicon, M1–M4. PyTorch uses it as device `mps`.
```bash
pip install torch torchvision torchaudio
python -c "import torch; print(torch.backends.mps.is_available())"
pip install numpy pandas scikit-learn matplotlib tqdm
```
Check it worked: the second command should print `True`.

</details>

<details open>
<summary><b>Linux</b></summary>

One block: a private Python environment, gpu-relay, then Tailscale.
```bash
python3 -m venv ~/.gpu-relay/venv && source ~/.gpu-relay/venv/bin/activate
pip install --upgrade \
  https://github.com/chananagarv95-netizen/gpu-relay/archive/refs/heads/main.zip
curl -fsSL https://tailscale.com/install.sh | sh && sudo tailscale up
```
For NVIDIA GPUs, install PyTorch using the selector on pytorch.org.

</details>

---

## $ 2. Connect with Tailscale (once per friend)

1. Everyone installs Tailscale and signs in (step A above).
2. Each friend shares their laptop with you: open **login.tailscale.com/admin/machines** → click their laptop → **Share** → enter your email → you accept the invite.
3. Find their laptop's address on the same Machines page. It's a name like `ravi-laptop` or an IP like `100.101.102.103`.

---

## $ 3. Use it

### $ friend sharing a GPU

Start the worker (the part that waits for requests):
```
gpu-relay worker --name ravi
```
- It prints a **token** (a shared password). Send it to the sender once; it stays the same (saved in `~/.gpu-relay/relay-token.txt`).
- Leave the window open while you're happy to share. Each request shows who sent it and the exact command:
  ```text
  === Job request from garv@Garvs-MacBook-Air (100.64.0.7)
      project: my-project (12.4 MB)
      command: python train.py --epochs 10
  >>> Run this job on your GPU?
      Enter = yes, n + Enter = no (no answer in 180s = no)
  ```
- Press **Ctrl+C** to stop sharing.

> [!NOTE]
> On Windows, if the firewall asks, allow **Private networks**.

### $ sender

| Command | What it does |
|---|---|
| `gpu-relay add ravi <ravi's Tailscale address> <ravi's token>` | Save a friend. Once per friend. |
| `gpu-relay friends` | Who is online / busy / offline. |
| `gpu-relay send ./my-project "python train.py"` | Ask everyone free; first yes wins. |
| `gpu-relay send ./my-project "python train.py" --to ravi aman` | Ask only these friends. |
| `gpu-relay remove aman` | Forget a friend. |

The same commands as one copyable block:
```
# once per friend
gpu-relay add ravi <ravi's Tailscale address> <ravi's token>
# who is online / busy / offline
gpu-relay friends
# ask everyone free; first yes wins
gpu-relay send ./my-project "python train.py"
# ask only these friends
gpu-relay send ./my-project "python train.py" --to ravi aman
gpu-relay remove aman
```

> [!WARNING]
> **If `gpu-relay` is "not recognized" on Windows,** use `py -m gpu_relay` instead, for example `py -m gpu_relay worker --name ravi`.

### $ make your code work on any friend's GPU

This picks the best device that machine has (NVIDIA, Apple, or plain CPU):
```python
import torch
device = "cuda" if torch.cuda.is_available() else "mps" if torch.backends.mps.is_available() else "cpu"
model.to(device)
```
Save outputs such as checkpoints, plots and logs into the project folder. Every file the job creates or changes comes back to you.

---

## $ 4. Update everything

<details open>
<summary><b>Windows</b></summary>

```bat
py -m pip install --upgrade pip
py -m pip install --upgrade --force-reinstall ^
  https://github.com/chananagarv95-netizen/gpu-relay/archive/refs/heads/main.zip
winget upgrade -e --id Tailscale.Tailscale
winget upgrade -e --id Python.Python.3.12
```
GPU friends also run:
```bat
py -m pip install --upgrade torch torchvision torchaudio ^
  --index-url https://download.pytorch.org/whl/cu126
py -m pip install --upgrade numpy pandas scikit-learn matplotlib tqdm
```
Update the NVIDIA driver from the NVIDIA App.

</details>

<details open>
<summary><b>macOS</b></summary>

```bash
source ~/.gpu-relay/venv/bin/activate
pip install --upgrade pip
pip install --upgrade --force-reinstall \
  https://github.com/chananagarv95-netizen/gpu-relay/archive/refs/heads/main.zip
brew update && brew upgrade python@3.12 && brew upgrade --cask tailscale-app
```
GPU friends also run:
```bash
pip install --upgrade torch torchvision torchaudio \
  numpy pandas scikit-learn matplotlib tqdm
```

</details>

Check it worked: `gpu-relay --version` shows your version.

> [!TIP]
> Without internet, install a `.whl` file (a pre-built Python package) from the [Releases page](https://github.com/chananagarv95-netizen/gpu-relay/releases) instead: `pip install <file>.whl`.

---

## $ 5. Lab PCs (automatic mode)

For computers you have **permission** to use, such as college lab PCs. Nobody has to press Enter. Each PC runs one job at a time in the background, and you follow everything from a live dashboard on your Mac.

> [!IMPORTANT]
> **What a lab PC does, and what it never does** (useful for the permission letter):
>
> | Topic | Detail |
> |---|---|
> | Account | Jobs run as Windows' low-privilege **LOCAL SERVICE** account. That isn't an administrator, so it can't install software or change settings. The admin password is only needed once, to install. |
> | Priority | Jobs run at **normal priority** by default. They share the CPU fairly with what students run (browser, compiler), and the lab head can pick `low` instead so students always come first. See *Job priority* below. |
> | Folder | Everything lives in `C:\gpu-relay`. Students can't open that folder, so they can't read the token. |
> | Who can send jobs | Only someone with your token, and only over your private Tailscale network. The firewall rule accepts Tailscale addresses (`100.64.0.0/10`) only. |
> | Time limit | Every job has one (default 90 minutes), and it is stopped when that runs out. |
> | Sleep | The PC is kept awake while a job runs, and normal sleep comes back after. |
> | Pause or remove anytime | See the end of this section. |

### $ one-time preparation (on your Mac)

1. **Make a lab token** (one password shared by all lab PCs). Keep it secret and never put it on GitHub:
   ```bash
   python3 -c "import secrets; print(secrets.token_urlsafe(24))"
   ```
2. **Make a Tailscale auth key** so the PCs can join your network without anyone signing in.
   - Go to login.tailscale.com/admin/settings/keys → **Generate auth key**.
   - Turn **Reusable** on and leave tags empty. Untagged devices are free and unlimited, while the free plan allows only 50 tagged ones.
3. **Copy to a pendrive**, all in one folder: `gpu_relay-0.2.1-py3-none-any.whl` from the [Releases page](https://github.com/chananagarv95-netizen/gpu-relay/releases), plus `lab/install-lab-pc.ps1` and `lab/uninstall-lab-pc.ps1` from this repo.

### $ on each lab PC (once, by whoever has the admin password)

1. Plug in the pendrive.
2. Open **PowerShell as administrator** (Start → type PowerShell → right-click → Run as administrator).
3. Run (the backtick at the end of a line means "continues on the next line"; `E:\` is the pendrive's drive letter):
   ```powershell
   cd E:\
   powershell -ExecutionPolicy Bypass -File .\install-lab-pc.ps1 `
     -Token <lab token> -AuthKey <tskey-auth-...>
   ```

It takes about 5–10 minutes, mostly downloading PyTorch. Check it worked: it finishes with `OK: {"name": "lab1-pc07", ...}`. The PC's name is its Windows computer name in lower case. The worker then starts by itself at every boot, with no window.

Install options:

| Option | What it does |
|---|---|
| `-Priority low` | A student's program always wins the CPU, and jobs get whatever is left. The safest choice. |
| `-Priority normal` (default) | Jobs and students share the CPU equally. Fine for light use like a couple of Chrome tabs, browser games or an online compiler; a big offline compile takes a little longer. |
| `-Priority above-normal` | Jobs win the CPU. A training job uses every core, so the student's PC can stutter (typing lag, choppy games). Use it only on PCs nobody is sitting at. |
| `-Packages "numpy pandas opencv-python"` | Install the libraries your jobs need. The default is numpy, pandas, scikit-learn, matplotlib and tqdm. |
| `-AllowLan` | Same network instead of Tailscale: if you'll always be on the lab's network, install with this. Tailscale is still needed to reach the PCs from anywhere else. |

> [!WARNING]
> **"Reset on restart" software** (Deep Freeze, Reboot Restore and similar) wipes everything at each reboot. The lab admin must **thaw** the PC (or exclude `C:\gpu-relay` and the Python, Tailscale and scheduled-task changes) before installing, then freeze it again.

> [!TIP]
> **Tailscale re-login:** Tailscale signs devices out after 180 days. To avoid that, on login.tailscale.com/admin/machines open each lab PC's **⋯** menu → **Disable key expiry**.

### $ add the PCs (on your Mac)

```bash
# zsh expands {01..30} to lab1-pc01 … lab1-pc30
gpu-relay add-many <lab token> lab1-pc{01..30}
# which ones are online right now
gpu-relay friends --to "lab1-*"
# live page: which PCs are online
gpu-relay dashboard --to "lab*"
```

### $ run jobs

Put one command per line in a text file. Each line becomes one job on one free PC:
```text
# jobs.txt
python train.py --lr 0.1
python train.py --lr 0.01
python train.py --lr 0.001
python evaluate.py --fold 1
```
```bash
gpu-relay batch ./my-project jobs.txt --to "lab1-*" --time-limit 90
```

**The dashboard** opens at http://localhost:8766 and shows:
- every PC: online and free, running job N, or offline with when it was last seen
- every job: status, time used against the time limit, progress, and latest output line
- full output: click a job

Progress is the last `NN%` your program printed. tqdm bars work too.

**When jobs come back:** each job's files arrive as soon as it finishes, in `my-project/relay-results/batch-<date>/job001-lab1-pc07/`. Each job's full output is saved in `job001.log`.

**What happens when things go wrong:**

| Situation | What gpu-relay does |
|---|---|
| A student shuts the PC down mid-job | After 5 minutes unreachable (or straight away if the PC restarts), the job runs again on another free PC. It gives up after 3 PCs. |
| A job reaches `--time-limit` | It is stopped, and the files it saved so far (checkpoints!) come back. Status: `time limit`. |
| A job crashes | Status: `failed`, with its output in the log. It isn't re-run, since it would only crash again. |
| Your Mac sleeps or loses Wi-Fi | Lab jobs keep running. When the Mac is back, the batch carries on. |
| You close the Terminal window | Jobs keep running. Run `gpu-relay batch --resume my-project/relay-results/batch-<date>` to collect them. |
| You press Ctrl+C | The running jobs are cancelled on the lab PCs. Use `--resume` later to run the unfinished ones again. |

> [!TIP]
> **Fit jobs into a lab session.** Two lectures are about 100 minutes, so the default `--time-limit` is 90. Keep each job well under that, for example a few epochs or one setting per line. Also save a checkpoint into the project folder every epoch, so even a stopped job sends something useful back.

> [!NOTE]
> **CPU-only PCs.** Lab PCs usually have no NVIDIA GPU, so PyTorch runs on the CPU, and the device code in section 3 picks `cpu` automatically. One lab i5 is roughly as fast as a MacBook Air. The gain comes from running 30 jobs at once.

### $ pause or remove (on the lab PC, as administrator)

```powershell
# pause
Disable-ScheduledTask -TaskName gpu-relay; Stop-ScheduledTask -TaskName gpu-relay
# resume
Enable-ScheduledTask -TaskName gpu-relay; Start-ScheduledTask -TaskName gpu-relay
# remove everything
powershell -ExecutionPolicy Bypass -File .\uninstall-lab-pc.ps1
# ...and Tailscale
powershell -ExecutionPolicy Bypass -File .\uninstall-lab-pc.ps1 -RemoveTailscale
```
The worker's own log is `C:\gpu-relay\worker.log`.

---

## $ Notes

<details>
<summary>$ details: uploads, results, limits, maintainer notes (click to open)</summary>

- **What's uploaded:** the project folder, except `.git`, `node_modules`, `__pycache__`, `.venv`/`venv` and `relay-results`. It goes only to the friend who accepted.
- **What comes back:** only files the job created or changed, saved in `relay-results/<job-id>/`.
- **The command:**
  - `python …` runs with the Python that gpu-relay is installed in, so it uses that laptop's PyTorch.
  - Commands are a single program; `&&` and pipes are not supported, so for several steps write a script.
- **No answer:** after 180 s a request counts as "no". The friend can change this with `--approve-timeout`.
- **Stopping:** Ctrl+C on the sender stops the job on the friend's laptop.
- **Job files** stay on the friend's laptop in `~/.gpu-relay/jobs/<job-id>/`. They can delete old ones.
- **GPU memory:** a laptop RTX 3050 has 4–6 GB. Use small batch sizes and mixed precision (`torch.autocast`).
- **Without installing:** with just the file `gpu_relay.py`, run `python gpu_relay.py <same arguments>`.
- **Building the install file (maintainer):** `python3 -m pip wheel . --no-deps -w dist` creates `dist/gpu_relay-<version>-py3-none-any.whl`. Bump `version` in `pyproject.toml` and `__version__` in `gpu_relay.py` first.
- **Tests:** `python3 test_relay.py` (friends, Enter-to-approve) and `python3 test_lab.py` (lab mode: batch, time limit, shut-down PC, resume, Ctrl+C) run workers and a sender on one machine.

</details>

## $ cat LICENSE
MIT

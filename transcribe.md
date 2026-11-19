# How to transcribe meeting audio into text. (using local model)

```bash
wsl -d ubuntu-22.04 -u root
cd /mnt/c/Users/billr/Videos/Captures

git clone https://github.com/MahmoudAshraf97/whisper-diarization.git
pip install -c constraints.txt -r requirements.txt

python diarize.py -a /mnt/c/Users/billr/Videos/Captures/output.m4a --whisper-model large-v3-turbo
```


## Learning Resources
* https://github.com/openai/whisper
* https://github.com/m-bain/whisperx
* https://github.com/SYSTRAN/faster-whisper
* https://github.com/MahmoudAshraf97/whisper-diarization
* https://github.com/mutablelogic/go-whisper
* https://appliedgo.net/whisper-cli/
* https://github.com/ggml-org/whisper.cpp
* https://github.com/akash-joshi/better-whisper

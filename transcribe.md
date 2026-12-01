# How to transcribe meeting audio into text. (using local model)

## How do i extract audio from video file using ffmpeg?
```
ffmpeg -i `<video file name>` -vn -c:a copy output.m4a

ffmpeg -i '2026-11-30 15-02-58.mkv' -vn -c:a copy 2nd_meeting_paul.m4a

cd whisper-diarization/ 

python diarize.py -a /mnt/c/Users/billr/Videos/Captures/2nd_meeting_paul.m4a --whisper-model large-v3-turbo
```

```bash
wsl -d ubuntu-22.04 -u root
cd /mnt/c/Users/billr/Videos/Captures

git clone https://github.com/MahmoudAshraf97/whisper-diarization.git
pip install -c constraints.txt -r requirements.txt

python diarize.py -a /mnt/c/Users/billr/Videos/Captures/output.m4a --whisper-model large-v3-turbo
```

### Some issues are fixed by adding the `--no-stem` flag at the end of the command.
```
export LD_LIBRARY_PATH=$(python -c "import nvidia.cudnn, os; print(os.path.dirname(nvidia.cudnn.__file__) + '/lib')"):$LD_LIBRARY_PATH
python diarize.py -a /mnt/c/Users/billr/Videos/Captures/meetings/third/2nd_meeting_paul.m4a --whisper-model large-v3-turbo --no-stem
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

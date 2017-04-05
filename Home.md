Welcome to the GoTo-camp wiki!
import pyaudio
import wave, struct

FRAMERATE = 44100
BUFFER = 650

result = b""

seconds = 5
audio = pyaudio.PyAudio()
in_stream = audio.open(format=pyaudio.paInt16, channels=1,
                       rate=FRAMERATE, input=True, frames_per_buffer=BUFFER)

while True:
    s = 0
    k = 0
    for i in range(int(0.05 * FRAMERATE // BUFFER)):
        data = in_stream.read(BUFFER)
        frames = struct.unpack("<{0}h".format(len(data) // 2), data)
        for frame in frames:
            s += abs(frame)
        k += len(frames)
    print(s // k)
    if s // k > 1000:
        break
print('Начинаем запись')
result_frames = []

while True:
    s = 0
    k = 0
    for i in range(int(2 * FRAMERATE / BUFFER)):
        data = in_stream.read(BUFFER)
        frames = struct.unpack("<{0}h".format(len(data) // 2), data)
        result_frames += frames
        for frame in frames:
            s += abs(frame)
        k += len(frames)
    print(s // k)
    if s // k < 700:
        break
in_stream.stop_stream()

result_frames.reverse()
result = struct.pack("<{0}h".format(len(result_frames)), *result_frames)

out_stream = audio.open(format=pyaudio.paInt16, channels=1,
                        rate=FRAMERATE, output=True)
out_stream.write(result)

in_stream.start_stream()
while True:
    s = 0
    k = 0
    for i in range(int(0.05 * FRAMERATE // BUFFER)):
        data = in_stream.read(BUFFER)
        frames = struct.unpack("<{0}h".format(len(data) // 2), data)
        for frame in frames:
            s += abs(frame)
    k += len(frames)
    print(s // k)
    if s//k > 700:
        break
    print('Начинаем запись')
    result_frames = []
    while True:
        s = 0
        k = 0
        for i in range(int(0.1 * FRAMERATE / BUFFER)):
            data = in_stream.read(BUFFER)
            frames = struct.unpack("<{0}h".format(len(data) // 2), data)
            result_frames += f
            for frame in frames:
                s += abs(frame)
            k += len(frames)
            print(s // k)
for i in range(seconds * FRAMERATE // BUFFER):
    data = in_stream.read(BUFFER)
    result += data
in_stream.stop_stream()

frames = list(struct.unpack('<{0}h'.format(len(result)//2), result))
frames.reverse()
result = struct.pack("<{0}h".format(len(frames)), *frames)

out_stream = audio.open(format=pyaudio.paInt16, channels=1,
                        rate=FRAMERATE, output=True)
out_stream.write(result)


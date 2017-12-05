# Supported Windows as a Server

## Windows 7 Enterprise SP1


### WAVE_FORMAT_PCM
| wFormatTag | nChannels | nSamplesPerSec | nAvgBytesPerSec | nBlockAlign | wBitsPerSample | cbSize |
|------------|-----------|----------------|-----------------|-------------|----------------|--------|
| 0x000001   | 2         | 44100          | 176400          | 4           | 16             | 0      |


### WAVE_FORMAT_ADPCM
| wFormatTag | nChannels | nSamplesPerSec | nAvgBytesPerSec | nBlockAlign | wBitsPerSample | cbSize |
|------------|-----------|----------------|-----------------|-------------|----------------|--------|
| 0x000002   | 1         | 8000           | 4096            | 256         | 4              | 32     |
| 0x000002   | 1         | 11025          | 5644            | 256         | 4              | 32     |
| 0x000002   | 1         | 22050          | 11155           | 512         | 4              | 32     |
| 0x000002   | 1         | 44100          | 22179           | 1024        | 4              | 32     |
| 0x000002   | 2         | 8000           | 8192            | 512         | 4              | 32     |
| 0x000002   | 2         | 11025          | 11289           | 512         | 4              | 32     |
| 0x000002   | 2         | 22050          | 22311           | 1024        | 4              | 32     |
| 0x000002   | 2         | 44100          | 44359           | 2048        | 4              | 32     |

### WAVE_FORMAT_ALAW
| wFormatTag | nChannels | nSamplesPerSec | nAvgBytesPerSec | nBlockAlign | wBitsPerSample | cbSize |
|------------|-----------|----------------|-----------------|-------------|----------------|--------|
| 0x000006   | 2         | 22050          | 44100           | 2           | 8              | 0      |

### WAVE_FORMAT_DVI_ADPCM
| wFormatTag | nChannels | nSamplesPerSec | nAvgBytesPerSec | nBlockAlign | wBitsPerSample | cbSize |
|------------|-----------|----------------|-----------------|-------------|----------------|--------|
### WAVE_FORMAT_GSM610
| wFormatTag | nChannels | nSamplesPerSec | nAvgBytesPerSec | nBlockAlign | wBitsPerSample | cbSize |
|------------|-----------|----------------|-----------------|-------------|----------------|--------|
| 0x000031   | 1         | 8000           | 1625            | 65          | 0              | 2      |
| 0x000031   | 1         | 11025          | 2239            | 65          | 0              | 2      |
| 0x000031   | 1         | 22050          | 4478            | 65          | 0              | 2      |
| 0x000031   | 1         | 44100          | 8957            | 65          | 0              | 2      |
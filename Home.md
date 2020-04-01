Welcome to the NOKOlino_2 wiki!


### upload to jq6500

How to write dummy data
```
patric@patric-Aspire:/opt/work/repos/NOKOlino_2/linux_uploader$ ./jq6500 -W ../mp3/male/mp3_16MBit/* -
found a JQ6500 module on /dev/sg7
jq6500: flash content is too trivial for size detection.
Please write some dummy data to block 0 and repeat.
patric@patric-Aspire:/opt/work/repos/NOKOlino_2/linux_uploader$ ./jq6500 -W ../mp3/male/mp3_16MBit/* -f
found a JQ6500 module on /dev/sg7
uploading 1798642 bytes at offset 0x40000 ...
1798642 (100%) [--------------------------------------------------]

```
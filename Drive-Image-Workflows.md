### Create an empty drive image

```
>macio createimage mydrive.hda -size:2GB
Creating new 2147483648 byte drive image...
Finished writing image file "mydrive.hda."

>macio listpartitions mydrive.hda
Partition entries (location/size in blocks)

#  Type                 Name       Location  Size
-- -------------------- ---------- --------- --------
0  Apple_partition_map  Apple      1         63
1  Apple_Driver43       Macintosh  64        32
2  Apple_Free           Unused     96        4194208
```

From here you can use the image on a Mac directly and repartition/format at will. Another option is to extract the free partition and load it in an emulator, format it, install whatever, and put it back.

```
>macio extractpartition mydrive.hda freepartition -index:2
Extracting 2.0 GB "Unused" partition...
Extracted to: freepartition
```

After loading up with Basilisk and formatting, etc.

```
>macio replacepartition mydrive.hda freepartition -index:2
Make the target partition entry HFS? [yes/no]
y
Replacing "MacOS" partition...
Partition replaced.
```

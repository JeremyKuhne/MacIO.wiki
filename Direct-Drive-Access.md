Accessing drives directly is **DANGEROUS**. If you pick the wrong drive you can seriously ruin your day. I haven't done anything special to support this outside of avoiding things that don't play nice (like accessing the Length field on a Stream). I have NOT tested writing back to SCSI cards directly yet. Backing up your cards / files is always recommended. :)

## Windows

You can open a drive as a file using device syntax. Doing so requires running as administrator. This is useful for looking at SD cards used with SCSI2SD that use the card as a raw storage device.

### Finding the drive path

You can look in either the Task Manager or the Disk Management tool. In the Task Manager you'll see the actual drive number next to the drive letter on the Performance tab. For example "Disk 14 (J:) Removable".

The syntax for direct drive access (in this case) is `\\?\PhysicalDrive14`. You can pass this as the argument to `macio`. For example:

```
>macio lp \\?\PhysicalDrive14
Partition entries (location/size in blocks)

#  Type                 Name       Location  Size
-- -------------------- ---------- --------- --------
0  Apple_HFS            MacOS      96        4194176
1  Apple_partition_map  Apple      1         63
2  Apple_Driver43       Macintosh  64        32
3  Apple_Free           Extra      4194272   32
```
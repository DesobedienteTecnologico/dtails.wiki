# Steps to verify binary hashes yourself.

### 1º Mount the .img
```bash
mkdir iso_mounted
sudo mount -o loop offset=1048576 /route/to/your/image.img iso_mounted
```

### 2º Unsquashfs the filesystem
Now we need to "unwrap" the file system to get access to the binaries to be able to list the hash of every file.

```bash
sudo unsquashfs iso_mounted/live/filesystem.squashfs 
```

### 3º Create a list of hash-file from squashfs-root
```bash
sudo find squashfs-root -type f -exec md5sum {} \; > checksums1.md5
```

It creates a file called checksums1.md5

Do the step nº 3 after the creation of your custom OS and see the hash differences (if there were) with:

### DIFF
```bash
diff --color checksums1.md5 checksums2.md5
```

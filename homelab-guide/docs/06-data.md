# 6. Moving data and backing it up

After installing ZimaOS I uploaded my data to it. This is the step where care pays off most, because your files are the only part of the server you cannot download again.

## Plan the folders first

Decide on a simple structure before copying. A messy upload stays messy for years.

| Folder | Contents |
| --- | --- |
| Documents | Certificates, coursework and forms |
| Photos | Sorted by year and month |
| Videos | Recordings and projects |
| Software | Installers you want to keep |
| Backups | Copies from other devices |
| Archive | Old things you rarely open |

Keep names short and avoid unusual symbols. Put dates in year-month-day order so they sort correctly.

## Choose how to copy

The **web page** upload is easy and fine for small amounts. For large collections, a **network share** is usually better. Share a folder from ZimaOS, then open it in Windows File Explorer using two backslashes and the server address. Sign in if asked. You can then drag files as you would between two drives.

A **USB drive** plugged straight into the server can be fastest for very large sets. Copy from it using the ZimaOS file manager.

## Copy in batches

1. Start with a small test folder.
2. Open a few files from the server to check them.
3. Move on to one large category at a time.
4. Compare the file count and total size on both sides.
5. Keep the originals until you have a second backup.

Copy first and delete later. A move operation that fails halfway can leave you unsure where things are.

## Verify your copies

On Windows you can produce a fingerprint of a file in PowerShell.

```powershell
Get-FileHash "D:\Photos\example.jpg"
```

Run it on the original and on the copy. Matching results mean the contents are identical. For large folders, comparing counts and sizes and then opening random files is a sensible minimum.

## Phone photos

You may want your phone to send photos to the server. Use the backup method offered by ZimaOS or a photo app from the store, and test it with a few pictures first. Check that the files arrive at full quality and that videos come across too. Keep the originals on the phone or in cloud storage until you trust the process.

## Backups

<img src="../images/06-backup.svg" alt="Three copies, two kinds of storage, one elsewhere, then test a restore" width="520">

A server holding the only copy of your files is not a backup. A common target is the 3-2-1 idea. Keep three copies, use two kinds of storage and keep one copy away from home.

A practical beginner version looks like this.

- The working copy on the server.
- A second copy on an external drive that you connect on a schedule and then unplug.
- A third copy of the most important files in a cloud service or at a trusted place elsewhere.

An unplugged drive cannot be changed by a mistake or malware on your network.

## Test a restore

Pick a file, pretend it is gone and bring it back from the backup. Do this every few months. A backup that has never been restored is only a hope.

## Do not forget app data

Your files are one thing. App settings and databases are another. Vaultwarden, AdGuard Home and Uptime Kuma each keep data in their own folders. Find those folders in the app settings and include them in backups. Stop the app before copying its database so the copy is consistent.

## Sharing links

If you share a file by link, share only what is needed, remove the link afterwards and remember that a link is only reachable where the server is reachable. With a private tailnet, someone outside it will not be able to open an internal address.

## A monthly routine

| Task | Check |
| --- | --- |
| Free space | Keep a healthy margin |
| Drive health | Look for warnings |
| External backup | Connect, copy and unplug |
| Restore test | One file every few months |
| Old files | Archive or remove |

---
name: organize-files
description: Organize files in Stelllink Drive by finding them, renaming them and moving them into folders. Use when the user asks to organize, sort, tidy, rename or move files kept in Stelllink, for example "organize my Stelllink files into folders", "Stelllinkのファイル整理をお願い", "스텔링크 파일 정리해 줘", "스텔링크 폴더 정리해 줘" or "스텔링크에서 파일 찾아 줘".
---

# Organize Stelllink files

1. Find the files with `stelllink_find_items` and the possible places with `stelllink_list_destinations`.
2. Before changing more than one file, show a short plan: current name, new name, and new folder. Wait for the user's approval.
3. Make missing folders with `stelllink_create_folder`, then rename or move each file with `stelllink_update_file`. Links and version history stay the same.
4. Report what was changed and list anything that failed.

These tools can't delete files or publish them. For those, point the user to the Stelllink app or website.

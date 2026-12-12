---
title: "WolvCTF 2026 – Pants on Fire"
date: 2026-12-12 09:00:00 +0200
solved: 2026-11-21 08:04:00 +0200
categories: [Events, WolvCTF 2026]
tags: [osint, geolocation, reverse-image-search, google-lens]
media_subpath: /assets/img/posts/
---

## **Challenge Information**
**Title:**  Pants on Fire  
**Category**:  OSINT  
**Platform:**  WolvCTF  
**Difficulty:**  
**Tags:**  OSINT, geolocation, reverse-image-search, google-lens  
**Date solved:**  21/11/2026 (DD/MM/YYYY)  
**Challenge Description**:  I found this screenshot from sometime in the past year when clearing out my screenshots folder, any chance you can tell me the name of the body of water?  

P.S. Use all lowercase for the flag, and replace spaces with dashes.  
**Files provided**:  dis.tar.gzip  

## **Environment and Tools** 
**Operating System**:  Kali Linux (Parallels)  
**Tools/ Software**:  Google (Brave)  
**Programming Languages (if any)**:  bash  

## **Recognition Pattern**
- A single screenshot and a question asking where/what it shows => geolocation OSINT
- Best first move is a reverse image search to find where else the picture appears

## **Approach and Methodology**
### **Initial Analysis**
The challenge gives one screenshot and asks for the name of a body of water, so this is a geolocation/reverse-image-search task.

### **Steps Taken**
Google search (reverse image) on the image.  
found an article that gave the name of the lake in Canada. (the image in the article was the same as the image provided)  
https://www.earth.com/climate/lightning-and-heat-sparked-hundreds-of-july-fires-in-canada/

wctf{lake-name}

## **Solution and Flag Retrieval**
Final Exploit / Command Used: reverse-image-searched the screenshot, read the lake name off the matching article, and formatted it lowercase with dashes  
wctf{lake-name}

## **Lessons Learned**
- a reverse image search often lands on a news article that names the exact location
- watch the flag formatting instructions (lowercase, spaces replaced with dashes)

## **References**
- Google reverse image search
- https://www.earth.com/climate/lightning-and-heat-sparked-hundreds-of-july-fires-in-canada/
- WolvCTF 2026 public challenges repo (https://github.com/WolvSec/WolvCTF-2026-Challenges-Public)

---
title: "Giving Codex a serial port on my Windows 98 ThinkPad"
date: "2026-11-30"
description: "How I got an Ethernet driver onto a Pentium ThinkPad over COM1, gave Codex a way to inspect the machine, and found a little of the 1999 web on its disk."
category: projects
tags: [coding-agents, retrocomputing, tools]
draft: true
---

I had an IBM ThinkPad 310ED, a 3Com Ethernet card, and an Ethernet driver on the wrong computer. The ThinkPad runs Windows 98 on a 133 MHz Pentium MMX with 16 MB of RAM and a 1.6 GB hard disk. On the back is a nine-pin serial port. I had a USB-to-serial adapter for my Mac, so I asked Codex to help me get the two machines talking.

Getting the driver across was the immediate problem. What I really wanted was to sit at the Mac, ask what was taking up space on the ThinkPad, and let Codex go find out. I had a specific requirement for the user interface, too. If I was going to spend time watching bytes cross a serial cable, I wanted a good progress bar.

## Getting the first executable across

Windows 98 already had half of what we needed. HyperTerminal could receive a file over COM1 using YMODEM. Codex wrote a sender for the Mac and two small programs for the ThinkPad, one for a DOS prompt and one for the Windows desktop. We tested the DOS listener in an x86 emulator and checked the sender against an independent YMODEM receiver before trying the laptop.

The connection was USB to RS-232 on the Mac, then a null-modem crossover to the ThinkPad. The crossover connects one machine’s transmit pin to the other machine’s receive pin. Both ends used 115200 baud, eight data bits, no parity, one stop bit, and no flow control. On the Mac I set `PORT` to the USB adapter’s device path and gave the sender the Windows executable.

```sh
python3 host/tplink.py --port "$PORT" bootstrap release/TPWIN98.EXE
```

The sender waits. On the ThinkPad, choose **Transfer → Receive File** in HyperTerminal, pick YMODEM, and point it at `C:\TPLINK`. The Mac supplies the filename and length.

There’s a small handoff that makes the whole thing work. Once `TPWIN98.EXE` is on disk, close HyperTerminal so it lets go of COM1. Start ThinkPad Serial Monitor and click **Connect**. Now the program answering on the other end of the same cable is ours.

[![The Mac sends TPWIN98.EXE to HyperTerminal over the null-modem cable. After HyperTerminal closes, the host console sends commands to ThinkPad Serial Monitor over the same COM1 connection and gets files, results, and screen images back.](/media/thinkpad-serial/com1-handoff.svg)](/media/thinkpad-serial/com1-handoff.svg)

## Giving Codex something to drive

The monitor looks a bit like a Windows 98 Task Manager. I can see memory use, thread counts, and how much data is moving in each direction. On the Mac I get a terminal UI with a transcript and the progress bar I asked for. Underneath that UI is a Python command-line tool. That last part is what made it useful to Codex. It can issue a request, read the result, and decide what to check next. All the ThinkPad has to run is the monitor.

Once the connection is configured, I can do all three of these from the Mac.

```sh
python3 host/tplink.py disk       # Where did the 1.6 GB go?
python3 host/tplink.py ps         # What is Windows running?
python3 host/tplink.py observe    # Bring back a picture of the desktop
```

The first real delivery was `NET574.CAB`, the 142,516-byte DOS driver kit for the 3Com 3C574-TX. After the upload the host read the whole file back over COM1 and compared its SHA-256 with the original. That explains a funny detail in the UI. An upload finishes with the traffic graph going the other way.

Getting the card working in Windows took its own driver and some clicking. At one point our driver-binding helper crashed and the **100** light on the dongle came on anyway. I was glad we still had the cable. We could ask Windows what it had loaded. Once the ThinkPad had a DHCP lease, it pinged the gateway three times and got three replies. The Mac could reach the same monitor over TCP. We interrupted the TCP connection on purpose. The next request got an answer over COM1, and we could switch back to Ethernet for bigger transfers.

How interactive is a serial port? One 800 × 600 capture of the ThinkPad’s Active Channels screen saver took 3.31 seconds over COM1. That’s plenty for “what’s on the screen right now?” In the emulator we tested the next step with Notepad. The host opened it, typed two lines, located the first line in a screenshot, clicked beside it, typed some more, and checked the pixels again.

## What I did with it

I wanted to see how the Pentium compared with the M5 Pro in my Mac. We ran the same little integer sieve on both. The ThinkPad managed about 150 passes a second in a Windows 98 DOS session. The Mac did about 40,941. Both found the same 3,512 primes. Call it **272× on this particular loop**. Getting that answer back from a real Pentium was half the fun.

The more useful discovery came while we were looking for space on the disk. I wanted to keep Office and Civilization II. Before clearing Internet Explorer’s cache, we backed it up over the working Ethernet connection and compared two reads. Among the files was CNN’s June 13, 1999 front page. There was also a western Massachusetts weather forecast, right down to the little 22News graphic with the overnight lows.

I’d started out wanting to copy a driver. What I ended up wanting to send my son was a link to that CNN page. We rendered the recovered HTML and artwork in a modern browser and in Internet Explorer 5 on an offline Windows 98 VM, so you can scroll the whole page or see what fit on an 800 × 600 screen. [The June 13 CNN front page](https://1999.doesthispersonexist.com/cnn/full) · [The 1999 web scrapbook](https://1999.doesthispersonexist.com/)

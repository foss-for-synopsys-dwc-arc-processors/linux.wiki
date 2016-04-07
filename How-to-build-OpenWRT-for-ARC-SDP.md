# Introduction

OpenWRT is an embedded Linux distribution that is typically meant to be used on wireless routers.
This article will show how to build OpenWRT to be run on ARC SDP development board.

Note even though ARC SDP has no built-in wireless interfaces it's possible to attach external USB Wi-Fi dongle and  then use ARC SDP as wireless access point.

Unfortunately not all USB Wi-Fi dongles may work in access point mode (most are supposed to be used only as wireless clients) and not all wireless chipsets are supported in recent versions of Linux kernel it makes sense to use USB Wi-Fi dongles based on Atheros so-called ath9k_htc chips: AR7010 (list of known devices with that chipset - https://wikidevi.com/wiki/Atheros_AR7010) or AR9271 (list of known devices with that chipset - https://wikidevi.com/wiki/Atheros_AR9271).

One of widely available dongles is TP-Link TL-WN722N (https://wikidevi.com/wiki/TP-LINK_TL-WN722N) and we use it as a reference device for OpenWRT on ARC SDP.
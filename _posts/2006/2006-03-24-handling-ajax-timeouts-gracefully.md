---
layout: post
title: "Handling AJAX timeouts gracefully"
date: 2006-03-24
tags: ["Thoughts"]
permalink: "/handling-ajax-timeouts-gracefully/"
---

We’ve been struggling to figure out how to handle an AJAX application when one of its web services becomes unavailable. The problem at least for me was how to check with JavaScript to see if a web service is down. After hitting a roadblock with JavaScript, I found [this post today](https://www.hugedomains.com/domain_profile.cfm?d=codejanitor&e=com) on using [Prototype](https://web.archive.org/web/20080708185736/http://prototype.conio.net/) to return a “network down” message if the web service is not available. Simple, clean and slick…

via [Ajaxian](http://ajaxian.com/archives/ajax-timeouts-with-prototype)

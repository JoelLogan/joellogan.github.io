---
last_modified_at: 2026-12-24
layout: post
title: "PreSonus Mixer Add-on"
description: "Control a PreSonus StudioLive mixer from Home Assistant"
category: "Software"
weight: 2
period: "2025 – 2026"
tech: "TypeScript, Node.js, Docker, MQTT, Home Assistant"
links:
  - label: "GitHub"
    url: "https://github.com/JoelLogan/presonus-studiolive-api"
---

A Home Assistant add-on for PreSonus StudioLive Series III mixing consoles. It gives each chosen channel a level slider and a mute switch that follow the mixer's real state, and it offers an HTTP API.

This is my fork of [presonus-studiolive-api](https://github.com/featherbear/presonus-studiolive-api), an unofficial library created by Andrew Wong. My fork adds the Home Assistant add-on, which I built with the help of AI coding agents.

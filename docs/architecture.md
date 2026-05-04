# Architecture

## Purpose

A mobile-first nutrition planner for quick day editing, product search, calendar history, profile-based macro targets and calm daily use.

## Main flow

`	ext
User -> Next.js app -> feature modules -> app store -> local repository -> browser storage
`

## Design notes

The storage layer is deliberately small so a future backend can replace local storage without rewriting the UI.

## Portfolio note

This repository is packaged for review. Some runtime integrations require local credentials or external services and are represented with .env.example instead of real secrets.

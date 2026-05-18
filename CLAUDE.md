# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-page static HTML app displaying the most frequently drawn numbers for two Brazilian lotteries: **Mega-Sena** and **Quina**.

## Architecture

The entire project is one self-contained file — `index.html` — with inline CSS and no JavaScript, build system, or dependencies. There is no server, no package manager, and no compilation step.

## Running the Project

Open `index.html` directly in a browser. No build or install step required.

## Key Details

- Language: `pt-BR`
- The numbers shown are hardcoded based on historical draw frequency.
- Styling uses a circular badge layout with lottery-specific color themes (green for Mega-Sena, purple for Quina).

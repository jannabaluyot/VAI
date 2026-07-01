# VisionAI

A mobile app built with Expo + React Native that captures a photo using your device camera, sends it to Google's Gemini Vision model, and displays a structured AI analysis of what's in the frame.

## Features
- Live camera capture with permission handling
- Photo preview before analysis
- AI-powered image analysis via Gemini (objects, context, activities, recommendations)

## Tech Stack
- Expo Router (file-based navigation)
- expo-camera
- Google Gemini API (gemini-2.5-flash)

## Setup
1. `npm install`
2. Add your Gemini API key to `.env`:
# Lotto Number Generator

## Overview

A simple, visually appealing web application to generate random lottery numbers. The application will feature a clean, modern design and provide an intuitive user experience.

## Project Outline

### Style and Design

*   **Layout:** A centered, clean layout that is mobile-responsive.
*   **Color Palette:** A modern and energetic color scheme.
    *   Background: A subtle texture will be applied.
    *   Primary Colors: Blues and Purples for a calm yet engaging feel.
    *   Accent Colors: A vibrant color for the call-to-action button and generated numbers.
*   **Typography:** Clear, readable fonts with a modern aesthetic. Expressive font sizes will be used to create a visual hierarchy.
*   **Visual Effects:**
    *   Soft drop shadows on elements to create a sense of depth.
    *   A "glow" effect on interactive elements like the button.
*   **Iconography:** Icons will be used to enhance understanding and visual appeal.

### Features

*   **Number Generation:** Generate 6 unique random numbers between 1 and 45.
*   **Display:** The generated numbers will be displayed in a visually distinct and appealing manner.
*   **Interactivity:** A clear call-to-action button to generate the numbers.
*   **Web Component:** A custom element `<lotto-ball>` will be created to display each lottery number, encapsulating its style and behavior.

## Current Plan

*   **`index.html`:** Create the basic structure of the application with a title, a container for the lottery numbers, and a button.
*   **`style.css`:** Implement the modern design, including layout, colors, typography, and visual effects.
*   **`main.js`:**
    *   Create the `LottoBall` web component.
    *   Implement the lottery number generation logic.
    *   Add an event listener to the button to trigger the number generation and display.

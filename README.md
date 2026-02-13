# 🛰️ Satellite Circles: Click-and-Reveal Interactive

A sleek, responsive, and interactive UI component designed for "click-and-reveal" learning activities. This tool features a central "Hub" that displays detailed information when users interact with the surrounding "Satellite" circles.

## ✨ Features

* **Dynamic Orbit Layout:** Satellite circles are mathematically positioned in an arc around the central hub.
* **Interactive Storytelling:** Clicking a satellite circle triggers a smooth animation, highlighting the active selection and revealing corresponding text in the center.
* **Active State Feedback:** The selected circle changes color (Teal), grows in size, and gains a distinct border to provide clear visual confirmation to the user.
* **Fully Responsive:** The entire layout (including circle diameters and orbit radius) scales dynamically for desktop, tablet, and mobile screens using a mix of CSS Flexbox and JavaScript calculations.
* **Modern Professional Aesthetic:** Built with a "Navy, Teal, and Mint" brand palette and the clean Inter typeface.

## 🛠️ Technical Breakdown

* **HTML5:** Structured for accessibility and semantic clarity.
* **Tailwind CSS:** Utilized for rapid utility styling and responsive layout management.
* **Vanilla JavaScript (ES6+):** * **Trigonometry-based Positioning:** Uses sine and cosine functions to calculate the $(x, y)$ coordinates of satellite circles along a circular path.
    * **Dynamic Resizing:** Includes a resize listener that recalculates positions and scale in real-time as the browser window changes.
    * **State Management:** Tracks active selections to update the DOM without the need for heavy frameworks.

## 🎨 Brand Palette Mapping

| Element | Color | Hex |
| :--- | :--- | :--- |
| **Primary Hub** | Dark Blue | `#1f2a52` |
| **Active Highlight** | Teal | `#00bec7` |
| **Page Background** | Light Cyan | `#d2f0f0` |
| **Inactive Satellites** | Grey | `#abb5bf` |

## 🚀 How to Customize

1.  **Change Content:** Update the `sectionsData` array in the `<script>` tag to change the titles and descriptions.
2.  **Adjust Orbit:** Modify the `LEFT_SLOT_ANGLE_STEP_DEGREES` or `PADDING_FROM_LARGE_CIRCLE` variables to change how spread out the satellites appear.
3.  **Theming:** Update the CSS variables at the top of the `<style>` block to match your own brand colors.

## 📄 License

This project is an open-source interactive template. Feel free to use it for educational or corporate training modules.

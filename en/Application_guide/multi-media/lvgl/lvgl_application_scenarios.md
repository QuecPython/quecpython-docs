# LVGL - Application Scenarios

## Overview

QuecPython LVGL is already deployed in the following scenarios, covering HMI from small wearables to outdoor large screens:

- **Smartwatches**: always-on watch face plus function list; small screen, touch input, tight power budget
- **Electronic student cards**: status bar plus icon menu; key-driven, lightweight UI
- **Two-wheeler dashboards**: real-time speed, battery and mileage; readable in strong sunlight
- **Intercoms**: channel and contact lists; fast status feedback
- **Charging piles**: idle guidance, live charging data and payment results; long-term outdoor operation

What these scenarios share: modest screen size, limited RAM, and long unattended runtime. The sections below break each scenario down into screen layout and implementation advice. For widget APIs see [Common Widgets](./lvgl_control.md); for hardware bring-up see [Workflow](./lvgl_flow.md).

| Scenario | Screen | UI focus | Primary constraint |
| --- | --- | --- | --- |
| Smartwatch | 1.3–1.5 inch, round or square | Always-on face, three-level navigation | Power and redraw area |
| Student card | 1.4–2.0 inch, around 240×240 | Status bar, icon menu | Key operation, RAM |
| Two-wheeler dashboard | 3.5–5 inch, 480×320 to 800×480 | Large numeric readouts, meter animation | Sunlight readability, refresh rate |
| Intercom | 1.1–1.8 inch, around 128×160 | Channel/contact list | Response time, backlight |
| Charging pile | 4.3–7 inch, 480×272 to 1024×600 | Guidance, live data, result page | Outdoor conditions, uptime |

## Development Recommendations

### Smartwatch

**Layout**: three levels — watch face, function list, function detail. The watch face is permanent and shows time, date, battery and signal; the function list is a grid or vertical list; detail pages are created on demand.

**Advice**

- Draw the watch face background with LVGL itself (solid color, gradient, `lv.arc()` for ticks). A full-screen bitmap costs decode RAM for nothing.
- Refresh time once per second; there is no need for a high-frame-rate animation. Update only the labels that change, not the whole screen.
- On round panels the corners are clipped: keep critical content inside the inscribed circle.
- Delete function pages when leaving them instead of keeping every page resident; prepare data before switching to avoid visible lag.
- When the screen goes off, follow the sleep sequence in [Notes](./lvgl_notes.md): display off, touch suspended, backlight off, then reverse the order to wake up.

### Electronic Student Card

**Layout**: status bar (signal, battery, time) at the top, icon grid as the main menu, and sub-pages for calling, SMS, positioning and settings.

**Advice**

- Keys are the primary input, touch is optional. Map key events to an LVGL input group (`lv.group`) so focus moves between icons and list items, and always give the focused element a clear selected state.
- Build the status bar as a container of its own; on page switches update its content instead of recreating the objects, which avoids flicker.
- Prefer font symbols or small SJPG icons over many PNG files.
- Lay the main menu out as a fixed grid sized to the panel width; no scrolling.

### Two-wheeler Dashboard

**Layout**: speed, battery, mileage, gear and fault codes always visible; a self-test animation plays once at boot.

**Advice**

- Use a large trimmed font for numbers (see [Font Library](./lvgl_fontlib.md)) so values are readable at a glance while riding.
- Render speed with `lv.meter()` or `lv.arc()` and limit refresh to 5–10 Hz; slow variables such as mileage and battery can update once per second.
- Redraw only the changed area instead of reloading the whole screen; when data arrives over UART or CAN, cache it and let the UI thread read the latest value.
- Reserve animation for boot self-test and mode changes; stop it after one play to avoid burning CPU.
- Persist mileage and similar values outside the UI layer.

### Intercom

**Layout**: channel or contact list as the main page, with PTT state, volume, battery and signal indicators overlaid.

**Advice**

- Use `lv.list()` and drive it from the keys; for long lists render only the visible rows rather than creating every item up front.
- PTT needs immediate visual feedback (state icon or a screen border color change) with higher priority than other updates.
- Turn the backlight off on timeout in idle, and wake on key or PTT press; keep the wake-up path free of slow initialization.
- Give frequently used functions such as flashlight and emergency call dedicated keys and fixed icons instead of burying them in menus.

### Charging Pile

**Layout**: idle guidance (QR code, operating hints) → charging (voltage, current, energy, duration, cost) → payment result, with a fault overlay when something goes wrong.

**Advice**

- Display the QR code as a pre-generated image rather than redrawing it on every boot. When rotating ads or guide images, enable the image cache described in [Notes](./lvgl_notes.md) (`lv.img.cache_set_size()`, up to 16 images).
- Refresh voltage, current and energy once per second and update only the value labels; if you plot with `lv.chart()`, cap the number of points so history does not grow without bound.
- Use large fonts and high-contrast colors for critical messages (faults, payment failures), and state the next action explicitly.
- For long outdoor operation, turn the backlight off in idle and sleep on demand; the UI must stay usable without live network data and update only the affected area when data arrives.
- Cap the dwell time on the result page and return to idle automatically so an old order is never left on screen.

## General Advice

1. **Bring up the panel first**: finish LCD, touch and display-driver initialization per [Workflow](./lvgl_flow.md) and fill the screen with a solid color before adding LVGL pages.
2. **Budget the frame buffer**: a display buffer costs `width × height × 2` bytes; larger buffers refresh more smoothly but consume RAM, so small panels should prioritize free memory.
3. **Pick image formats per need**: PNG for transparency, JPG for photos, SJPG to save RAM. On external quad-SPI flash, enable the cache and never use SJPG.
4. **Trim fonts per scenario**: keep only the characters the UI actually uses — CJK fonts dominate ROM/RAM usage.
5. **Pair refresh with sleep**: lower the refresh rate when the UI is static and sleep whenever possible; this saves more power than any rendering optimization.
6. **Keep objects and styles alive**: define widgets and styles that must persist as globals so garbage collection does not reclaim them and break the UI.

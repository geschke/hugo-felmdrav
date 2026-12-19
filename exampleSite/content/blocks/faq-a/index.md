---
title: "Frequently asked questions"
open_first: true
items:
  - question: "Does Felmdrav load anything from other servers?"
    answer: "No. Bootstrap, Bootstrap Icons and the scripts are shipped with the theme. The optional Google Fonts and analytics settings are off by default."
  - question: "Can I use my own colors?"
    answer: "Pick one of the Bootswatch variants with `params.theme.bootstrap_theme`, or set Bootstrap's CSS variables with `params.theme.css_vars`."
  - question: "Does it support dark mode?"
    answer: |
      Yes. Set `params.theme.color_mode` to `light`, `dark` or `auto`.

      With `params.navbar.color_mode_toggle = true` visitors can switch it themselves.
  - question: "Can I use several FAQ blocks on one page?"
    answer: "Yes. Each block gets its own IDs, so opening a question in one block does not affect another."
---

# Ship•A•Long

An interactive maritime mystery and hidden-object voyage across the world's oceans.

- **Live Web Build (v2 Beta):** https://digital-projects-lb.github.io/ship-a-long/
- **Original Unity Prototype (v1):** https://violetchai.itch.io/ship-a-long
- **Product Case Study:** https://digital-projects-lb.github.io/product-portfolio/

---

## Overview

**The Astoria Chronicles** blends narrative mystery fiction with casual hidden-object exploration, port-by-port souvenir collecting, and onboard promenade minigames. Players board _The Astoria_ and follow Claire, Meera, and Herbert across oceans and seas, uncovering and investigating cruise-ship mysteries.

## Key Features

- **The Astoria Chronicles — _The Sapphire Voyage_:** The first playable beta featuring 11 ports and 55 scenes. It takes the player on a Mediterranean odyssey spanning Barcelona, Palma de Mallorca, Ajaccio, Pisa, Rome, Naples, Fincantieri, Venice, Olympia, Mykonos, and Athens.
- **Hidden-Object Scenes & Guided Hints:** 5-item scene hunts with radial-cooldown spiral hints, idle stardust highlights, and responsive percentage-based scaling across desktop, mobile, and tablet landscape viewports.
- **Multi-Profile Local Save System:** Instant passenger check-in and profile switching (`localStorage`) designed for shared family devices without requiring accounts or backend servers.
- **Onboard Boutique, Library & Promenade Activities:** Spend earned Passenger Points on port-specific keepsakes, read serialised voyage chapters, or play _High Tea Tic-Tac-Toe_, _Palm Court Memory Match_, and _Poolside Trivia_.

## Architecture & Evolution (v1 Unity → v2 Web)

- **v1 Prototype (Unity / itch.io):** Built initial mechanics, world navigation, and scene interaction flows in Unity.
- **v2 Web Rebuild (Vanilla JS + Static Pipeline):** Re-architected into a zero-backend HTML5/CSS3/ES6+ progressive web app to eliminate heavy engine load times and support instant mobile and tablet browser play.
- **Automated Build Pipeline:** Developed in a private source repository and compiled via GitHub Actions (`terser` JS minification + `csso` CSS compression) into a lightweight static GitHub Pages bundle.
- **Measurement (GA4):** Tracks route selection (`select_voyage_route`), port progression (`enter_port_scene`), individual object discovery (`find_hidden_object`), hint usage (`hint_used`), and novel reads (`read_voyage_novel`).

## Product Roadmap & Next Steps

1. **Complete Full Voyage Novel & Additional Routes:** Finish writing _The Astorine Sapphire_ novel and unlock the three remaining global itineraries (_The Golden Scarab_, _The Emerald Voyage_, and _The Pearl Borealis Voyage_).
2. **Hidden-Object Gameplay Polish:** Add unlocked port-to-port map replay indicators, tactile miss-click visual ripples, a live `X / 5 Found` counter, and automatic Library chapter unlocks per port completed.
3. **3D Exploration Prototype:** Explore transitioning future maritime voyages into an interactive 3D environment.

## Copyright & Intellectual Property

© 2026 digital-projects-lb. All rights reserved.  
All original story text, characters (_Claire_, _Meera_, _Herbert_, _The Trivia Sisters_, _The Astoria_, _The Astorine Sapphire_, _The Golden Scarab_, _The Emerald Voyage_, _The Pearl Borealis Voyage_), custom scene compositions, and game code are protected creative works. Public repository access is provided for beta playtesting and portfolio evaluation only.

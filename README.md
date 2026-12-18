# Jazeee Arcade

[Arcade](https://games.jazeee.com/) · [Play The Beast Within](https://games.jazeee.com/the-beast-within/)

GitHub Pages serves `site/` plus the production build of [The Beast Within](https://github.com/jazeee/the-beast-within) from its main branch. The build includes the game's credits and font licenses. The game repository does not need credentials for the arcade.

Merges to the arcade's main branch deploy immediately. The **Publish arcade** workflow also checks the game revision hourly and skips unchanged versions. Use [Run workflow](https://github.com/jazeee/games/actions/workflows/pages.yml) on main for an immediate refresh.

Pages settings: GitHub Actions source, custom domain `games.jazeee.com`, HTTPS enforced. DNS: `games` CNAME `jazeee.github.io`.

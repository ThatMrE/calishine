# Cali Shine

Cali Shine is the marketing site for a B2B accelerated-aging technology. It uses ultrasonic and acoustic micro-cavitation to give whiskey, bourbon, rum, tequila, and other spirits a barrel-aged profile in days instead of years, for craft distilleries and contract manufacturers.

**Live:** [https://calishine.co](https://calishine.co)

## Local development

The site is a single static page. There is no install step and no build.

From the repository root, start a local server:

```bash
python3 -m http.server 8080
```

Open [http://localhost:8080](http://localhost:8080).

Netlify publishes this directory as-is (`publish = "."` in `netlify.toml`). Pushing the default branch deploys the same files that the local server shows.

## License

[MIT](LICENSE) © 2026 Elliot Roth

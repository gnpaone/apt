# gnpaone APT Repository

Shared GPG-signed APT repository hosted on GitHub Pages for **all** Debian and Ubuntu derivatives (`amd64` & `arm64`).

## User Install

```sh
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://gnpaone.github.io/apt/KEY.gpg -o /etc/apt/keyrings/gnpaone.gpg
echo "deb [signed-by=/etc/apt/keyrings/gnpaone.gpg] https://gnpaone.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/gnpaone.list
sudo apt update
```

## License

MIT License — see [LICENSE](LICENSE).

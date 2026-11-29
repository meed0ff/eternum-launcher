# Репозиторий сборки Eternum

Этот репозиторий хранит манифест сборки (`manifest.json`), конфигурацию (`repo_config.json`), конфиги и кастомные моды для **Eternum Launcher**.

---

### Как устроено распространение файлов
Все файлы сборки — моды из `mods/`, а также `config/`, `defaultconfigs/`, `resourcepacks/`, `shaderpacks/`, `kubejs/`, `datapacks/`, `options.txt`, `servers.dat` и архивы `bundles/*.zip` — хранятся в этом репозитории и скачиваются игроками с **GitLab Raw**.

---

### Как обновлять сборку
* **Через GUI-менеджер (`Eternum Modpack Manager`):** выберите папку сборки, при необходимости поменяйте ядро/версию/моды и нажмите **«🚀 СОБРАТЬ И ЗАГРУЗИТЬ НА GITLAB»** (поддерживает работу без установленного Git).
* **Через консольный генератор / Python:**
  ```bash
  python3 generate_manifest.py
  git add .
  git commit -m "Update modpack"
  git push gitlab main
  ```
  После пуша игроки получат обновление автоматически при следующем нажатии **«ИГРАТЬ»** в лаунчере.

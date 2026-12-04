# Zadanie 3 — Konteneryzacja usługi llamafile (Qwen3.5-0.8B)

## 1. Opis architektury i decyzje projektowe
* **Model i środowisko:** `Qwen3.5-0.8B` w formacie `llamafile`, uruchomiony na maszynie wirtualnej z systemem Debian (`debian:trixie-slim`) z silnikiem Docker.
* **Wielostopniowy `Dockerfile`:** w etapie `builder` pobierany jest plik `llamafile` za pomocą `curl` oraz weryfikowana jego suma kontrolna `SHA-256` (`sha256sum -c -`). Obraz końcowy (`runtime`) bazuje na konkretnym tagu `debian:trixie-slim` (bez `latest`) i nie zawiera `curl` ani narzędzi budowania.
* **Bezpieczeństwo i limity:** proces działa jako użytkownik nieuprzywilejowany (`appuser`, UID/GID `10001`). Konfiguracja w `compose.yaml` określa politykę restartu `unless-stopped`, `HEALTHCHECK` oraz limity zasobów (`mem_limit: 2g`, `cpus: "2.0"`).
* **Sieć:** port usługi jest wystawiony wyłącznie na interfejsie host-only (`192.168.56.101:8080`), dzięki czemu API jest dostępne z gospodarza po tym adresie, a nie z pozostałych interfejsów.
* **Wagi modelu w obrazie (zamiast wolumenu):** wagi zostały włączone do obrazu kontenera na etapie budowy. Zapewnia to spójność i powtarzalność wdrożenia (zweryfikowana suma SHA-256 i brak zależności od zewnętrznego wolumenu przy starcie), kosztem większego rozmiaru obrazu.

## 2. Pliki konfiguracyjne

### `Dockerfile`
```dockerfile
# --- Etap 1: Pobranie i weryfikacja sumy SHA-256 ---
FROM debian:trixie-slim AS builder

ARG LLAMAFILE_URL
ARG LLAMAFILE_SHA256

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build

RUN curl -fsSL "${LLAMAFILE_URL}" -o /build/model.llamafile \
    && echo "${LLAMAFILE_SHA256}  /build/model.llamafile" | sha256sum -c - \
    && chmod 0755 /build/model.llamafile

# --- Etap 2: Obraz uruchomieniowy bez narzędzi budowania ---
FROM debian:trixie-slim AS runtime

ENV HOME=/app \
    APE_CACHE_PATH=/tmp/ape \
    PORT=8080 \
    MODEL_PATH=/app/model.llamafile \
    THREADS=4

RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid 10001 --home-dir /app --shell /usr/sbin/nologin appuser

WORKDIR /app

COPY --from=builder /build/model.llamafile /app/model.llamafile

RUN mkdir -p /tmp/ape \
    && chown -R appuser:appgroup /app /tmp/ape

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=5s --start-period=20s --retries=3 \
    CMD ["/bin/sh", "-c", "hex=$(printf '%04X' \"${PORT:-8080}\"); grep -qiE \":${hex} \" /proc/net/tcp /proc/net/tcp6 2>/dev/null || exit 1"]

CMD ["/bin/sh", "-c", "exec \"$MODEL_PATH\" --server  --host 0.0.0.0 --port \"$PORT\" --threads \"$THREADS\""]
```

### `compose.yaml`
```yaml
services:
  llamafile:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        LLAMAFILE_URL: ${LLAMAFILE_URL}
        LLAMAFILE_SHA256: ${LLAMAFILE_SHA256}
    image: ${IMAGE_NAME}
    container_name: llamafile-service
    env_file:
      - .env
    environment:
      PORT: ${PORT:-8080}
      MODEL_PATH: ${MODEL_PATH:-/app/model.llamafile}
      THREADS: ${THREADS:-4}
    ports:
      - "${HOST_ONLY_IP:-192.168.56.101}:${PORT:-8080}:${PORT:-8080}"
    restart: unless-stopped
    mem_limit: ${MEM_LIMIT:-2g}
    cpus: "${CPU_LIMIT:-2.0}"
```

### `.env.example`
```env
HOST_ONLY_IP=192.168.56.101
PORT=8080
MODEL_PATH=/app/model.llamafile
THREADS=4
MEM_LIMIT=2g
CPU_LIMIT=2.0
IMAGE_NAME=twoj_login/llamafile-service:1.0
LLAMAFILE_URL=https://twoj-link-do-pliku.llamafile
LLAMAFILE_SHA256=TUTAJ_WKLEJ_SUME_SHA256
```

*(Plik `.env` przechowuje lokalne wartości zmiennych i jest wykluczony z repozytorium przez `.gitignore`.)*

## 3. Instrukcja odtworzenia na nowej maszynie
1. Zainstaluj silnik Docker oraz wtyczkę Docker Compose na maszynie wirtualnej (Debian) i upewnij się, że usługa `docker` działa.
2. Sklonuj repozytorium i przejdź do katalogu zadania:
   ```bash
   git clone <URL_REPOZYTORIUM>
   cd <katalog_repozytorium>/zadanie3
   ```
3. Wyłącz i zatrzymaj ewentualną starą usługę `systemd` z zadania 2, aby nie zajmowała portu `8080`.
4. Utwórz plik `.env` na podstawie `.env.example` i uzupełnij zmienne (`HOST_ONLY_IP`, `PORT`, `MODEL_PATH`, `THREADS`, `MEM_LIMIT`, `CPU_LIMIT`, `IMAGE_NAME`, `LLAMAFILE_URL`, `LLAMAFILE_SHA256`).
5. Zbuduj obraz i uruchom usługę w tle:
   ```bash
   docker compose up -d --build
   ```
6. Sprawdź status kontenera oraz healthcheck:
   ```bash
   docker compose ps
   ```
7. Wypchnij zbudowany obraz do rejestru:
   ```bash
   docker push patinara/llamafile-service:1.0
   ```

## 4. Wyniki weryfikacji i pomiarów

### Rozmiar obrazu (`docker image ls`)
* **Co to jest / co pokazuje:** lista lokalnych obrazów Docker wraz z ich rozmiarem (`DISK USAGE` / `CONTENT SIZE`), potwierdzająca obecność zbudowanego obrazu `patinara/llamafile-service:1.0`.
* **Komenda:**
  ```bash
  sudo docker image ls
  ```
* **Zrzut ekranu / wynik polecenia:**
![wynik polecenia `sudo docker image ls`.]("C:\Users\biedr\Pictures\Screenshots\dokk1.png")

### Nasłuchiwanie na porcie (`ss -tlnp`)
* **Co to jest / co pokazuje:** lista aktywnych gniazd TCP w stanie nasłuchiwania (`LISTEN`), potwierdzająca, że port `8080` jest powiązany wyłącznie z adresem interfejsu host-only (`192.168.56.101:8080`), a nie ze wszystkimi interfejsami (`0.0.0.0:8080`).
* **Komenda:**
  ```bash
  ss -tlnp
  ```
* **Zrzut ekranu / wynik polecenia:**
  > Wklej tutaj zrzut ekranu lub wynik polecenia `ss -tlnp`.

### Status kontenera i healthcheck (`docker compose ps`)
* **Co to jest / co pokazuje:** bieżący stan kontenera `llamafile-service`, przekierowanie portu `192.168.56.101:8080->8080/tcp` oraz status `healthy` po przejściu testu zdrowia.
* **Komenda:**
  ```bash
  sudo docker compose ps
  ```
* **Zrzut ekranu / wynik polecenia:**
  > Wklej tutaj zrzut ekranu lub wynik polecenia `sudo docker compose ps`.

### Pomiary zasobów i czasu
* **Zużycie pamięci kontenera (`docker stats`):** `610.5 MiB` (przy widocznym limicie `5 GiB` w `docker stats` oraz `mem_limit: 2g` w `compose.yaml`) — komenda: `sudo docker stats --no-stream llamafile-service`.
* **Czas ładowania modelu:** model został załadowany w logach serwera po ok. `27,6 s` od startu (`0.00.065.872` → `0.02.759.663`) — komendy: `sudo docker inspect --format='Created={{.Created}} Started={{.State.StartedAt}}' llamafile-service` oraz `sudo docker compose logs | grep -E "loading model|model loaded|listening on"`.
* **Czas odpowiedzi na zapytanie (`time curl`):** całkowity czas żądania `5,762 s` (`prompt_ms: ~559 ms`, `predicted_ms: ~5121 ms` dla 29 tokenów).

### Przykładowe zapytanie `curl` i odpowiedź modelu
* **Co to jest / co pokazuje:** wywołanie endpointu czatu REST API na adresie interfejsu host-only (`192.168.56.101:8080`) wraz z pełną odpowiedzią JSON zwróconą przez model oraz czasem wykonania polecenia.
* **Komenda:**
  ```bash
  time curl -s http://192.168.56.101:8080/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{"model":"Qwen3.5-0.8B-Q8_0.gguf","messages":[{"role":"user","content":"Odpowiedz jednym zdaniem: czym jest Docker?"}],"max_tokens":60}'
  ```
* **Zrzut ekranu / odpowiedź modelu:**
  > Wklej tutaj zrzut ekranu lub odpowiedź JSON (`"Docker to framework umożliwiający tworzenie, uruchamianie i zarządzanie aplikacjami oraz środowiskami w sposób automatyczny."`).

## 5. Porównanie: `systemd` (zadanie 2) vs kontener Docker (zadanie 3)

| Kryterium | Jednostka `systemd` (zadanie 2) | Kontener Docker (`compose.yaml` + `Dockerfile`) |
| :--- | :--- | :--- |
| **Zajmowane miejsce na dysku** | Bezpośrednio plik modelu/binarki (~1,23 GB) oraz pliki jednostki/logów bez warstw obrazu | Większe ze względu na warstwy obrazu (`debian:trixie-slim`, warstwę z modelem i metadane obrazu — patrz `docker image ls`) |
| **Czas od uruchomienia do pierwszej odpowiedzi** | Start jednostki `systemd` + wczytanie modelu do pamięci (kilkanaście–kilkadziesiąt sekund zależnie od zasobów VM) | Start kontenera + wczytanie modelu w logach (~`27,6 s`) + czas wygenerowania odpowiedzi (`~5,8 s` w teście `curl`) |
| **Zużycie pamięci** | Bezpośrednie zużycie RAM przez proces `llamafile` na hoście (na tej podstawie dobrano limit `2g`) | W pomiarze `docker stats`: `610.5 MiB` (przy limicie `5 GiB` w `docker stats` oraz `mem_limit: 2g` w `compose.yaml`) |
| **Liczba kroków na nowej maszynie** | Więcej kroków ręcznych: pobranie i weryfikacja modelu, konfiguracja środowiska, utworzenie i aktywacja jednostki `systemd` | Mniej kroków odtworzeniowych: instalacja Dockera, pobranie repozytorium, uzupełnienie `.env` z `.env.example` i `docker compose up -d` |
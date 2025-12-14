// 1) Pega tu API key de Geoapify aquí:
const GEOAPIFY_API_KEY = "62a6d2094c124eecac4cbab24a419539";

// Endpoints
const GEOAPIFY_REVERSE = "https://api.geoapify.com/v1/geocode/reverse";
const RESTCOUNTRIES_ALPHA = "https://restcountries.com/v3.1/alpha/";

const $ = (id) => document.getElementById(id);

const form = $("form");
const latInput = $("lat");
const lonInput = $("lon");
const statusBox = $("status");
const resultBox = $("result");
const countryNameEl = $("countryName");
const countryMetaEl = $("countryMeta");
const flagEl = $("flag");
const btn = $("btn");
const rnd = $("rnd");

function setStatus(msg) {
  statusBox.textContent = msg;
}

function setLoading(isLoading) {
  btn.disabled = isLoading;
  rnd.disabled = isLoading;
}

function parseIntegerStrict(value, label) {
  // Acepta "40" o " 40 " y rechaza "40.2"
  const s = String(value).trim();
  if (!/^[-+]?\d+$/.test(s)) throw new Error(`${label} debe ser un número entero (sin decimales).`);
  return parseInt(s, 10);
}

function validateLatLon(lat, lon) {
  if (lat < -90 || lat > 90) throw new Error("La latitud debe estar entre -90 y 90.");
  if (lon < -180 || lon > 180) throw new Error("La longitud debe estar entre -180 y 180.");
}

async function reverseGeocodeCountry(lat, lon) {
  // Pedimos "type=country" para que vaya al grano
  const url = new URL(GEOAPIFY_REVERSE);
  url.searchParams.set("lat", String(lat));
  url.searchParams.set("lon", String(lon));
  url.searchParams.set("type", "country");
  url.searchParams.set("format", "json");
  url.searchParams.set("lang", "es");
  url.searchParams.set("apiKey", GEOAPIFY_API_KEY);

  const res = await fetch(url.toString());
  if (!res.ok) throw new Error(`Geoapify: error HTTP ${res.status}`);
  const data = await res.json();

  const first = data?.results?.[0];
  if (!first || !first.country_code) return null;

  return {
    country: first.country || "País desconocido",
    countryCode2: String(first.country_code).toUpperCase(), // ISO alpha-2
  };
}

async function fetchFlagFromRestCountries(alpha2) {
  // Pedimos solo los campos que necesitamos
  const url = `${RESTCOUNTRIES_ALPHA}${encodeURIComponent(alpha2)}?fields=name,flags,cca2`;
  const res = await fetch(url);
  if (!res.ok) throw new Error(`REST Countries: error HTTP ${res.status}`);
  const arr = await res.json();

  const item = Array.isArray(arr) ? arr[0] : arr;
  const flagUrl = item?.flags?.svg || item?.flags?.png;
  const nameCommon = item?.name?.common;

  if (!flagUrl) throw new Error("No encontré URL de bandera en REST Countries.");
  return { flagUrl, nameCommon };
}

function showResult({ countryEs, alpha2, countryEnMaybe, flagUrl, lat, lon }) {
  resultBox.hidden = false;
  countryNameEl.textContent = countryEs;
  const extraName = countryEnMaybe ? ` · (REST Countries: ${countryEnMaybe})` : "";
  countryMetaEl.textContent = `Código: ${alpha2} · Coordenadas: ${lat}, ${lon}${extraName}`;
  flagEl.src = flagUrl;
  flagEl.alt = `Bandera de ${countryEs} (${alpha2})`;
}

function hideResult() {
  resultBox.hidden = true;
  flagEl.removeAttribute("src");
}

async function handleSubmit(evt) {
  evt.preventDefault();
  hideResult();

  if (!GEOAPIFY_API_KEY || GEOAPIFY_API_KEY.includes("PEGA_TU_API_KEY")) {
    setStatus("Falta tu API key de Geoapify. Ábreme script.js y pega la clave en GEOAPIFY_API_KEY.");
    return;
  }

  try {
    setLoading(true);
    setStatus("Buscando país…");

    const lat = parseIntegerStrict(latInput.value, "Latitud");
    const lon = parseIntegerStrict(lonInput.value, "Longitud");
    validateLatLon(lat, lon);

    const geo = await reverseGeocodeCountry(lat, lon);
    if (!geo) {
      setStatus("No pude determinar un país para ese punto (¿mar/oceáno?). Prueba otras coordenadas.");
      return;
    }

    setStatus(`País detectado: ${geo.country} (${geo.countryCode2}). Cargando bandera…`);

    const rc = await fetchFlagFromRestCountries(geo.countryCode2);

    showResult({
      countryEs: geo.country,
      alpha2: geo.countryCode2,
      countryEnMaybe: rc.nameCommon,
      flagUrl: rc.flagUrl,
      lat,
      lon,
    });

    setStatus("Listo ✅");
  } catch (err) {
    setStatus(`Error: ${err.message}`);
  } finally {
    setLoading(false);
  }
}

form.addEventListener("submit", handleSubmit);

rnd.addEventListener("click", () => {
  // Ejemplos (enteros) para probar rápido
  const examples = [
    { lat: 40, lon: -3 },   // Madrid aprox.
    { lat: 48, lon: 2 },    // París aprox.
    { lat: -34, lon: -58 }, // Buenos Aires aprox.
    { lat: 35, lon: 139 },  // Tokio aprox.
  ];
  const ex = examples[Math.floor(Math.random() * examples.length)];
  latInput.value = ex.lat;
  lonInput.value = ex.lon;
  setStatus("Ejemplo puesto. Dale a “Mostrar bandera”.");
});

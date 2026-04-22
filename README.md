<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Map Kecamatan Mapanget</title>

  <link rel="stylesheet" href="css/leaflet.css">
  <link rel="stylesheet" href="css/L.Control.Layers.Tree.css">
  <link rel="stylesheet" href="css/qgis2web.css">
  <link rel="stylesheet" href="css/fontawesome-all.min.css">
  <link rel="stylesheet" href="css/leaflet.photon.css">

  <style>
    * {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      min-height: 100%;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(180deg, #07152d 0%, #092044 100%);
      color: #fff;
      overflow-x: hidden;
      overflow-y: auto;
    }

    body {
      display: block;
    }

    .topbar {
      width: 100%;
      background: linear-gradient(90deg, #063fbe 0%, #001fb4 50%, #00109a 100%);
      text-align: center;
      padding: 26px 14px 18px;
      border-bottom: 1px solid rgba(72, 161, 255, 0.4);
      box-shadow: 0 6px 18px rgba(0,0,0,0.25);
    }

    .topbar h1 {
      margin: 0;
      font-size: 22px;
      font-weight: 800;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: #f8fbff;
    }

    .topbar p {
      margin: 8px 0 0;
      font-size: 15px;
      font-weight: 600;
      color: #cfe4ff;
    }

    .container {
      max-width: 980px;
      margin: 0 auto;
      padding: 18px 12px 40px;
    }

    .map-shell {
      background: rgba(12, 27, 58, 0.95);
      border: 2px solid #178dff;
      border-radius: 22px;
      padding: 10px;
      box-shadow: 0 10px 28px rgba(0,0,0,0.28);
      overflow: hidden;
    }

    #map {
      width: 100%;
      height: 420px;
      border-radius: 18px;
      overflow: hidden;
    }

    .coord-bar {
      margin-top: 10px;
      background: rgba(255,255,255,0.06);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 14px;
      color: #eaf2ff;
    }

    .card {
      margin-top: 16px;
      background: linear-gradient(180deg, rgba(23,43,84,0.98) 0%, rgba(24,45,88,0.96) 100%);
      border: 1px solid rgba(76, 142, 255, 0.22);
      border-radius: 22px;
      padding: 20px 18px;
      box-shadow: 0 8px 24px rgba(0,0,0,0.18);
    }

    .card h2 {
      margin: 0 0 14px;
      font-size: 18px;
      color: #b9d8ff;
      font-weight: 800;
    }

    .card p,
    .card li {
      font-size: 15px;
      line-height: 1.8;
      color: #eef4ff;
    }

    .card ul {
      margin: 0;
      padding-left: 24px;
    }

    .focus-btn {
      display: inline-block;
      margin-top: 14px;
      border: none;
      cursor: pointer;
      padding: 14px 22px;
      border-radius: 999px;
      font-size: 15px;
      font-weight: 700;
      color: #fff;
      background: linear-gradient(90deg, #2e8fff 0%, #66b8ff 100%);
      box-shadow: 0 8px 20px rgba(59, 147, 255, 0.35);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 14px;
    }

    .mini-box {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.05);
      border-radius: 14px;
      padding: 10px 12px;
      font-size: 14px;
      color: #e9f2ff;
    }

    .leaflet-popup-content-wrapper {
      border-radius: 14px;
    }

    .leaflet-popup-content {
      font-size: 13px;
      line-height: 1.5;
      min-width: 220px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    td {
      padding: 5px 6px;
      vertical-align: top;
      border-bottom: 1px solid #ececec;
    }

    @media (max-width: 768px) {
      .topbar h1 {
        font-size: 18px;
      }

      .topbar p {
        font-size: 14px;
      }

      #map {
        height: 360px;
      }

      .grid-2 {
        grid-template-columns: 1fr;
      }

      .card p,
      .card li {
        font-size: 14px;
      }
    }
  </style>
</head>
<body>

  <div class="topbar">
    <h1>🗺️ MAP KECAMATAN MAPANGET</h1>
    <p>Kelurahan Paniki Dua 💙</p>
  </div>

  <div class="container">
    <div class="map-shell">
      <div id="map"></div>
      <div class="coord-bar">
        <strong>Koordinat Mouse:</strong>
        <span id="mouse-coords">Gerakkan kursor di atas peta</span>
      </div>
    </div>

    <div class="card">
      <h2>✨ Tentang Peta</h2>
      <p>
        Peta ini menampilkan wilayah Paniki Dua, Kecamatan Mapanget, dengan fokus pada kawasan rawan banjir,
        rawan longsor, titik rawan spesifik, pemukiman, drainase, hunian dekat sempadan / tebing,
        lahan pengembangan, dan jalur evakuasi.
      </p>
      <button class="focus-btn" onclick="focusToData()">📍 Lihat Fokus Lokasi</button>
    </div>

    <div class="card">
      <h2>📌 Objek yang Dipetakan</h2>
      <ul>
        <li>Rawan Banjir – Drainase GPI</li>
        <li>Rawan Banjir – Kairagi Dua</li>
        <li>Rawan Banjir – Koridor A.A. Maramis</li>
        <li>Rawan Longsor – Tanah Coklat</li>
        <li>Rawan Longsor – Lereng Perumahan Baru</li>
        <li>Titik Rawan – Tanah Coklat Paniki Dua</li>
        <li>Pemukiman – Griya Paniki Indah</li>
        <li>Pemukiman – Royal Paniki Residence</li>
        <li>Pemukiman – Salak Asri</li>
        <li>Drainase – Saluran Utama GPI</li>
        <li>Drainase – Arah Kairagi</li>
        <li>Hunian Sempadan – Tanah Coklat</li>
        <li>Hunian Sempadan – Drainase GPI</li>
        <li>Lahan Pengembangan – Tanah Coklat</li>
        <li>Lahan Kosong – Paniki Dua Timur</li>
        <li>Jalur Evakuasi – A.A. Maramis</li>
        <li>Jalur Evakuasi – GPI</li>
      </ul>
    </div>

    <div class="card">
      <h2>🧑‍💻 Pembuat</h2>
      <p><strong>Nama:</strong> Diva Camelia</p>
      <p><strong>NIM:</strong> 241011060014</p>
      <p><strong>Sistem Informasi A</strong></p>

      <div class="grid-2">
        <div class="mini-box">Tema: Biru elegan</div>
        <div class="mini-box">Basemap: Satellite</div>
        <div class="mini-box">Marker: Titik bulat biru</div>
        <div class="mini-box">Wilayah: Paniki Dua</div>
      </div>
    </div>

    <div class="card">
      <h2>⚠️ Catatan</h2>
      <p>
        Titik pada peta dibuat sebagai titik kerja pemetaan wilayah Paniki Dua berdasarkan lokasi yang tersedia.
        Jika nanti sudah memiliki koordinat survei yang lebih presisi, maka nilai latitude dan longitude dapat langsung diperbarui.
      </p>
    </div>
  </div>

<script src="js/qgis2web_expressions.js"></script>
<script src="js/leaflet.js"></script>
<script src="js/L.Control.Layers.Tree.min.js"></script>
<script src="js/leaflet.rotatedMarker.js"></script>
<script src="js/leaflet.pattern.js"></script>
<script src="js/leaflet-hash.js"></script>
<script src="js/Autolinker.min.js"></script>
<script src="js/rbush.min.js"></script>
<script src="js/labelgun.min.js"></script>
<script src="js/labels.js"></script>
<script src="js/leaflet.photon.js"></script>
<script src="data/GPILAPANGANPANIKIDUA_1.js"></script>

<script>
  var map = L.map('map', {
    zoomControl: false,
    maxZoom: 28,
    minZoom: 1
  });

  L.control.zoom({ position: 'topleft' }).addTo(map);
  var hash = new L.Hash(map);

  map.createPane('pane_GoogleSatellite_0');
  map.getPane('pane_GoogleSatellite_0').style.zIndex = 400;

  var layer_GoogleSatellite_0 = L.tileLayer(
    'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
    {
      pane: 'pane_GoogleSatellite_0',
      opacity: 1,
      attribution: 'Tiles © Esri'
    }
  ).addTo(map);

  var bounds_group = new L.featureGroup([]);
  var markerGroup = L.layerGroup().addTo(map);

  function focusToData() {
    if (bounds_group.getLayers().length > 0) {
      map.fitBounds(bounds_group.getBounds(), { padding: [30, 30] });
    }
  }

  function getFeatureCenter(feature) {
    try {
      var temp = L.geoJSON(feature);
      return temp.getBounds().getCenter();
    } catch (e) {
      return null;
    }
  }

  /* =========================
     DATA POPUP OBJEK
     URUTAN HARUS SAMA DENGAN DATA TITIK DI FILE JS
     ========================= */
  var objekInfo = [
    {
      nama: "Rawan Banjir – Drainase GPI",
      kategori: "rawan banjir",
      deskripsi: "Area sekitar drainase GPI yang berpotensi mengalami genangan saat curah hujan tinggi."
    },
    {
      nama: "Rawan Banjir – Kairagi Dua",
      kategori: "rawan banjir",
      deskripsi: "Titik rawan banjir pada arah Kairagi Dua yang perlu mendapat perhatian saat musim hujan."
    },
    {
      nama: "Rawan Banjir – Koridor A.A. Maramis",
      kategori: "rawan banjir",
      deskripsi: "Koridor jalan A.A. Maramis dengan potensi banjir yang dapat mengganggu akses masyarakat."
    },
    {
      nama: "Rawan Longsor – Tanah Coklat",
      kategori: "rawan longsor",
      deskripsi: "Lokasi lereng tanah coklat yang memiliki potensi longsor terutama saat hujan deras."
    },
    {
      nama: "Rawan Longsor – Lereng Perumahan Baru",
      kategori: "rawan longsor",
      deskripsi: "Kawasan lereng di sekitar perumahan baru yang berisiko mengalami pergerakan tanah."
    },
    {
      nama: "Titik Rawan – Tanah Coklat Paniki Dua",
      kategori: "titik rawan",
      deskripsi: "Titik rawan spesifik di wilayah Tanah Coklat Paniki Dua yang memerlukan pemantauan."
    },
    {
      nama: "Pemukiman – Griya Paniki Indah",
      kategori: "pemukiman",
      deskripsi: "Area pemukiman Griya Paniki Indah yang menjadi bagian dari wilayah pengamatan."
    },
    {
      nama: "Pemukiman – Royal Paniki Residence",
      kategori: "pemukiman",
      deskripsi: "Kawasan hunian Royal Paniki Residence yang dipetakan dalam sistem ini."
    },
    {
      nama: "Pemukiman – Salak Asri",
      kategori: "pemukiman",
      deskripsi: "Wilayah pemukiman Salak Asri yang termasuk dalam objek hasil pemetaan."
    },
    {
      nama: "Drainase – Saluran Utama GPI",
      kategori: "drainase",
      deskripsi: "Saluran drainase utama di area GPI yang berperan dalam aliran air permukaan."
    },
    {
      nama: "Drainase – Arah Kairagi",
      kategori: "drainase",
      deskripsi: "Jalur drainase yang mengarah ke kawasan Kairagi dan menjadi bagian penting pengendalian limpasan."
    },
    {
      nama: "Hunian Sempadan – Tanah Coklat",
      kategori: "hunian sempadan",
      deskripsi: "Hunian yang berada dekat area sempadan di wilayah Tanah Coklat."
    },
    {
      nama: "Hunian Sempadan – Drainase GPI",
      kategori: "hunian sempadan",
      deskripsi: "Hunian yang berada dekat sempadan drainase GPI dan perlu diperhatikan dari sisi risiko."
    },
    {
      nama: "Lahan Pengembangan – Tanah Coklat",
      kategori: "lahan pengembangan",
      deskripsi: "Area Tanah Coklat yang diidentifikasi sebagai lahan yang masih dapat dikembangkan."
    },
    {
      nama: "Lahan Kosong – Paniki Dua Timur",
      kategori: "lahan kosong",
      deskripsi: "Wilayah lahan kosong di bagian Paniki Dua Timur yang masuk dalam data pemetaan."
    },
    {
      nama: "Jalur Evakuasi – A.A. Maramis",
      kategori: "jalur evakuasi",
      deskripsi: "Koridor A.A. Maramis yang dapat digunakan sebagai jalur evakuasi utama saat kondisi darurat."
    },
    {
      nama: "Jalur Evakuasi – GPI",
      kategori: "jalur evakuasi",
      deskripsi: "Jalur masuk Griya Paniki Indah yang dapat digunakan sebagai akses evakuasi lokal."
    }
  ];

  function popupHTML(info, latlng) {
    return `
      <div style="
        min-width:240px;
        max-width:300px;
        font-family:Segoe UI, sans-serif;
        line-height:1.6;
      ">
        <div style="
          font-size:18px;
          font-weight:800;
          color:#1554c0;
          margin-bottom:8px;
        ">
          ${info.nama}
        </div>

        <div style="
          font-size:14px;
          font-weight:700;
          color:#2f64c7;
          margin-bottom:10px;
        ">
          Kategori: ${info.kategori}
        </div>

        <div style="
          font-size:14px;
          color:#333;
          margin-bottom:10px;
        ">
          ${info.deskripsi}
        </div>

        <div style="
          font-size:12px;
          color:#666;
          border-top:1px solid #e5e5e5;
          padding-top:8px;
        ">
          <strong>Lat:</strong> ${latlng ? latlng.lat.toFixed(6) : '-'}<br>
          <strong>Lng:</strong> ${latlng ? latlng.lng.toFixed(6) : '-'}
        </div>
      </div>
    `;
  }

  function polygonStyle() {
    return {
      color: '#55d5ff',
      weight: 2,
      fillColor: '#59d8ff',
      fillOpacity: 0.12
    };
  }

  var featureIndex = 0;

  var dataLayer = new L.geoJson(json_GPILAPANGANPANIKIDUA_1, {
    style: polygonStyle,

    pointToLayer: function(feature, latlng) {
      var idx = featureIndex;
      var info = objekInfo[idx] || {
        nama: "Objek Pemetaan",
        kategori: "objek",
        deskripsi: "Deskripsi belum diisi."
      };

      var marker = L.circleMarker(latlng, {
        radius: 11,
        fillColor: '#2f63e0',
        color: '#7fe4ff',
        weight: 3,
        opacity: 1,
        fillOpacity: 0.95
      });

      marker.bindPopup(popupHTML(info, latlng), {
        maxWidth: 320
      });

      bounds_group.addLayer(marker);
      featureIndex++;
      return marker;
    },

    onEachFeature: function(feature, layer) {
      var geomType = feature.geometry ? feature.geometry.type : '';
      if (geomType !== 'Point') {
        var idx = featureIndex;
        var info = objekInfo[idx] || {
          nama: "Objek Pemetaan",
          kategori: "objek",
          deskripsi: "Deskripsi belum diisi."
        };

        var center = getFeatureCenter(feature);
        layer.setStyle(polygonStyle());
        bounds_group.addLayer(layer);

        if (center) {
          var marker = L.circleMarker(center, {
            radius: 11,
            fillColor: '#2f63e0',
            color: '#7fe4ff',
            weight: 3,
            opacity: 1,
            fillOpacity: 0.95
          });

          marker.bindPopup(popupHTML(info, center), {
            maxWidth: 320
          });

          markerGroup.addLayer(marker);
          bounds_group.addLayer(marker);
        }

        featureIndex++;
      }
    }
  });

  map.addLayer(dataLayer);

  if (bounds_group.getLayers().length > 0) {
    map.fitBounds(bounds_group.getBounds(), { padding: [30, 30] });
  } else {
    map.setView([1.521, 124.854], 15);
  }

  map.on('mousemove', function(e) {
    var el = document.getElementById('mouse-coords');
    if (el) {
      el.innerHTML = 'Lat: ' + e.latlng.lat.toFixed(6) + ' | Lng: ' + e.latlng.lng.toFixed(6);
    }
  });
</script>
</body>
</html>

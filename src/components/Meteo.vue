<template>
    <div class="meteo-page">
        <!-- Arrière-plan animé -->
        <div class="background-animation"></div>
        
        <div class="content">
            <!-- En-tête avec titre -->
            <div class="header-section">
                <h1 class="main-title">
                    <span class="title-icon">🌍</span> CIELZEN
                </h1>
                <p class="subtitle">Découvrez la météo de votre ville</p>
            </div>

            <!-- Barre de recherche stylisée -->
            <div class="search-section">
                <div class="search-container">
                    <input 
                        type="text" 
                        class="search-input" 
                        id="position" 
                        v-model="requete" 
                        v-on:keypress.enter="goMeteo"
                        placeholder="Recherchez une ville..."
                    >
                    <span 
                        v-if="requete" 
                        class="clear-icon" 
                        @click="requete = ''"
                        title="Effacer"
                    >
                        ✕
                    </span>
                    <button class="search-btn" @click="goMeteo">
                        <span>🔍</span>
                    </button>
                </div>
            </div>

            <!-- Message d'erreur personnalisé -->
            <transition name="error-slide">
                <div v-if="erreur" class="error-container">
                    <div class="error-content">
                        <div class="error-icon">❌</div>
                        <div class="error-text">
                            <h3 class="error-title">Oups! Ville non trouvée</h3>
                            <p class="error-message">{{ erreur }}</p>
                        </div>
                        <button class="error-close" @click="erreur = ''">✕</button>
                    </div>
                    <div class="error-loader"></div>
                </div>
            </transition>

            <!-- Affichage des données météo -->
            <div v-if="temps" class="weather-display">
                
                <!-- En-tête avec localisation stylisée -->
                <div class="location-header">
                    <div class="location-main">
                        <h2 class="city-name">
                            <span class="city-icon">🏙️</span> {{ temps.name }}
                        </h2>
                        <div class="location-details">
                            <div class="detail-item">
                                <span class="detail-label">Pays</span>
                                <span class="detail-value">{{ getCountryName(temps.sys.country) }}</span>
                            </div>
                            <div class="detail-item">
                                <span class="detail-label">Continent</span>
                                <span class="detail-value">{{ getContinent(temps.coord.lat, temps.coord.lon) }}</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Grille des informations météo -->
                <div class="weather-grid">
                    
                    <!-- Card Température -->
                    <div class="weather-card card-temperature">
                        <div class="card-header">
                            <span class="card-icon">🌡️</span>
                            <span class="card-title">Température</span>
                        </div>
                        <div class="card-value">
                            {{ temps.main.temp.toFixed(1) }}°C
                        </div>
                        <div class="card-detail">
                            Ressenti: {{ temps.main.feels_like.toFixed(1) }}°C
                        </div>
                    </div>

                    <!-- Card Conditions -->
                    <div class="weather-card card-conditions">
                        <div class="card-header">
                            <span class="card-icon">{{ getWeatherEmoji(temps.weather[0].main) }}</span>
                            <span class="card-title">Conditions</span>
                        </div>
                        <div class="card-value capitalize">
                            {{ temps.weather[0].description }}
                        </div>
                    </div>

                    <!-- Card Humidité -->
                    <div class="weather-card card-humidity">
                        <div class="card-header">
                            <span class="card-icon">💧</span>
                            <span class="card-title">Humidité</span>
                        </div>
                        <div class="card-value">
                            {{ temps.main.humidity }}%
                        </div>
                        <div class="humidity-bar">
                            <div class="humidity-fill" :style="{ width: temps.main.humidity + '%' }"></div>
                        </div>
                    </div>

                    <!-- Card Vitesse du vent -->
                    <div class="weather-card card-wind">
                        <div class="card-header">
                            <span class="card-icon">💨</span>
                            <span class="card-title">Vent</span>
                        </div>
                        <div class="card-value">
                            {{ temps.wind.speed.toFixed(1) }} m/s
                        </div>
                        <div class="card-detail">
                            Rafales: {{ (temps.wind.gust || temps.wind.speed * 1.5).toFixed(1) }} m/s
                        </div>
                    </div>

                    <!-- Card Pression -->
                    <div class="weather-card card-pressure">
                        <div class="card-header">
                            <span class="card-icon">🔽</span>
                            <span class="card-title">Pression</span>
                        </div>
                        <div class="card-value">
                            {{ temps.main.pressure }} hPa
                        </div>
                    </div>

                    <!-- Card Visibilité -->
                    <div class="weather-card card-visibility">
                        <div class="card-header">
                            <span class="card-icon">👁️</span>
                            <span class="card-title">Visibilité</span>
                        </div>
                        <div class="card-value">
                            {{ (temps.visibility / 1000).toFixed(1) }} km
                        </div>
                    </div>

                    <!-- Card Lever/Coucher du soleil -->
                    <div class="weather-card card-sun">
                        <div class="card-header">
                            <span class="card-icon">☀️</span>
                            <span class="card-title">Soleil</span>
                        </div>
                        <div class="sun-times">
                            <div class="sun-item">
                                <span class="sun-label">Lever</span>
                                <span class="sun-value">{{ formatTime(temps.sys.sunrise) }}</span>
                            </div>
                            <div class="sun-item">
                                <span class="sun-label">Coucher</span>
                                <span class="sun-value">{{ formatTime(temps.sys.sunset) }}</span>
                            </div>
                        </div>
                    </div>

                    <!-- Card Nébulosité -->
                    <div class="weather-card card-clouds">
                        <div class="card-header">
                            <span class="card-icon">☁️</span>
                            <span class="card-title">Nuages</span>
                        </div>
                        <div class="card-value">
                            {{ temps.clouds.all }}%
                        </div>
                        <div class="clouds-bar">
                            <div class="clouds-fill" :style="{ width: temps.clouds.all + '%' }"></div>
                        </div>
                    </div>

                </div>
            </div>

            <!-- Message si pas de données -->
            <div v-else class="no-data">
                <span class="empty-icon">🌤️</span>
                <p>Entrez le nom d'une ville pour découvrir sa météo...</p>
            </div>

            <!-- Copyright -->
            <div class="copyright">
                <p class="footer-text">&copy; 2026 CielZen. Réalisé par Fulgence ZOSSOU.</p>
            </div>

        </div>
    </div>
</template>

<script>

import axios from 'axios'

export default {
    name: 'AppMeteo',
    data() {
        return {
            requete: '',
            temps: undefined,
            erreur: '',
            api_code: '4aacaa184b35838fdfa2bd518f8c3c22',
            url_recherche: 'https://api.openweathermap.org/data/2.5/weather?'
        }
    },
    methods: {
        goMeteo: function(){
            this.erreur = '';
            axios
                .get(`${this.url_recherche}q=${this.requete}&units=metric&APPID=${this.api_code}&lang=fr`)
                .then(response => {
                    this.temps = response.data;
                })
                .catch(() => {
                    this.erreur = 'La ville "' + this.requete + '" n\'a pas été trouvée. Vérifiez l\'orthographe ou essayez une autre ville.';
                    this.temps = undefined;
                    setTimeout(() => {
                        if (this.erreur) {
                            this.erreur = '';
                        }
                    }, 5000);
                })
        },
        getWeatherEmoji: function(weather) {
            const emojis = {
                'Clear': '☀️',
                'Clouds': '☁️',
                'Rain': '🌧️',
                'Drizzle': '🌦️',
                'Thunderstorm': '⛈️',
                'Snow': '❄️',
                'Mist': '🌫️',
                'Smoke': '💨',
                'Haze': '🌫️',
                'Dust': '🌪️',
                'Fog': '🌫️',
                'Sand': '🌪️',
                'Ash': '🌋',
                'Squall': '💨',
                'Tornado': '🌪️'
            }
            return emojis[weather] || '🌤️'
        },
        formatTime: function(timestamp) {
            const date = new Date(timestamp * 1000)
            return date.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })
        },
        getCountryName: function(code) {
            const countries = {'FR':'France','GB':'Royaume-Uni','DE':'Allemagne','ES':'Espagne','IT':'Italie','US':'États-Unis','JP':'Japon','CN':'Chine','IN':'Inde','BR':'Brésil','CA':'Canada','AU':'Australie','MX':'Mexique','ZA':'Afrique du Sud','KR':'Corée du Sud','SN':'Sénégal','BJ':'Bénin','NG':'Nigéria','GH':'Ghana','KE':'Kenya','EG':'Égypte','MA':'Maroc','TN':'Tunisie','DZ':'Algérie','SG':'Singapour','TH':'Thaïlande','VN':'Vietnam','ID':'Indonésie','NZ':'Nouvelle-Zélande','RU':'Russie','RO':'Roumanie','GR':'Grèce','PL':'Pologne','SE':'Suède','NO':'Norvège','CH':'Suisse','AT':'Autriche','CZ':'République Tchèque','AR':'Argentine','CL':'Chili','CO':'Colombie','PE':'Pérou','VE':'Venezuela','PT':'Portugal','NL':'Pays-Bas','BE':'Belgique','DK':'Danemark','FI':'Finlande','IE':'Irlande','LU':'Luxembourg','MT':'Malte','CY':'Chypre','SI':'Slovénie','HR':'Croatie','HU':'Hongrie','SK':'Slovaquie','EE':'Estonie','LV':'Lettonie','LT':'Lituanie','BG':'Bulgarie','AL':'Albanie','MK':'Macédoine du Nord','ME':'Monténégro','RS':'Serbie','BA':'Bosnie-Herzégovine','XK':'Kosovo','IS':'Islande','TR':'Turquie','IL':'Israël','JO':'Jordanie','LB':'Liban','SY':'Syrie','IQ':'Irak','IR':'Iran','SA':'Arabie Saoudite','AE':'Émirats Arabes Unis','QA':'Qatar','KW':'Koweït','BH':'Bahreïn','OM':'Oman','YE':'Yémen','PK':'Pakistan','AF':'Afghanistan','UZ':'Ouzbékistan','KZ':'Kazakhstan','KG':'Kirghizistan','TJ':'Tadjikistan','TM':'Turkménistan','MN':'Mongolie','KP':'Corée du Nord','TW':'Taïwan','HK':'Hong Kong','MO':'Macao','MY':'Malaisie','PH':'Philippines','BN':'Brunei','KH':'Cambodge','LA':'Laos','MM':'Myanmar','LK':'Sri Lanka','NP':'Népal','BT':'Bhoutan','BD':'Bangladesh','MV':'Maldives','ET':'Éthiopie','TZ':'Tanzanie','UG':'Ouganda','RW':'Rwanda','BI':'Burundi','ZM':'Zambie','ZW':'Zimbabwe','MZ':'Mozambique','MG':'Madagascar','MW':'Malawi','AO':'Angola','NA':'Namibie','BW':'Botswana','LS':'Lesotho','SZ':'Eswatini','GQ':'Guinée Équatoriale','GA':'Gabon','CM':'Cameroun','TD':'Tchad','CF':'République Centrafricaine','CG':'République du Congo','CD':'République Démocratique du Congo','ST':'Sao Tomé-et-Principe','CV':'Cap-Vert','GM':'Gambie','SL':'Sierra Leone','LR':'Liberia','CI':'Côte d\'Ivoire','BF':'Burkina Faso','ML':'Mali','NE':'Niger','TG':'Togo','GW':'Guinée-Bissau','GN':'Guinée','UY':'Uruguay','PY':'Paraguay','BO':'Bolivie','EC':'Équateur','GY':'Guyana','SR':'Suriname','GF':'Guyane Française','JM':'Jamaïque','HT':'Haïti','DO':'République Dominicaine','CU':'Cuba','PR':'Porto Rico','TT':'Trinité-et-Tobago','BB':'Barbade','LC':'Sainte-Lucie','VC':'Saint-Vincent-et-les-Grenadines','GD':'Grenade','AG':'Antigua-et-Barbuda','DM':'Dominique','KN':'Saint-Kitts-et-Nevis','BS':'Bahamas','BZ':'Belize','GT':'Guatemala','HN':'Honduras','SV':'Salvador','NI':'Nicaragua','CR':'Costa Rica','PA':'Panama','FJ':'Fidji','WS':'Samoa','TO':'Tonga','VU':'Vanuatu','SB':'Îles Salomon','TV':'Tuvalu','KI':'Kiribati','MH':'Îles Marshall','FM':'Micronésie','PW':'Palaos','NR':'Nauru','CK':'Îles Cook','NU':'Niue','AS':'Samoa Américaines','GU':'Guam','MP':'Îles Mariannes du Nord','NC':'Nouvelle-Calédonie','PF':'Polynésie Française','WF':'Wallis-et-Futuna','TK':'Tokelau','PN':'Îles Pitcairn'};
            return countries[code] || code
        },
        getContinent: function(lat, lon) {
            // Europe
            if (lat >= 35 && lat <= 70 && lon >= -10 && lon <= 40) return '🌍 Europe';
            // Asie
            if (lat >= -10 && lat <= 70 && lon >= 40 && lon <= 180) return '🌏 Asie';
            // Afrique
            if (lat >= -35 && lat <= 35 && lon >= -20 && lon <= 50) return '🌍 Afrique';
            // Amérique du Nord
            if (lat >= 15 && lat <= 70 && lon >= -170 && lon <= -50) return '🌎 Amérique du Nord';
            // Amérique du Sud
            if (lat >= -55 && lat <= 15 && lon >= -85 && lon <= -35) return '🌎 Amérique du Sud';
            // Océanie
            if (lat >= -50 && lat <= 0 && lon >= 110 && lon <= 180) return '🌏 Océanie';
            return '🌍 Monde';
        }
    }
}
</script>

<style scoped>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.meteo-page {
    min-height: 100vh;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    position: relative;
    overflow: hidden;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-attachment: fixed;
}

/* Arrière-plan animé avec image météo */
.background-animation {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-image: url('../assets/paysage\ \(13\).jpg');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
    animation: float 8s ease-in-out infinite;
    pointer-events: none;
    z-index: 1;
    filter: brightness(1.1);
}

@keyframes float {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
}

.content {
    position: relative;
    z-index: 2;
    padding: 40px 20px;
    max-width: 1200px;
    margin: 0 auto;
}

/* En-tête */
.header-section {
    text-align: center;
    margin-bottom: 50px;
    animation: slideDown 0.8s ease-out;
}

@keyframes slideDown {
    from {
        opacity: 0;
        transform: translateY(-30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.main-title {
    font-size: 3.5rem;
    font-weight: 700;
    color: white;
    margin-bottom: 10px;
    text-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
    letter-spacing: 2px;
}

.title-icon {
    display: inline-block;
    margin-right: 15px;
    animation: spin 3s linear infinite;
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.subtitle {
    font-size: 1.2rem;
    color: rgba(255, 255, 255, 0.9);
    font-weight: 300;
}

/* Barre de recherche */
.search-section {
    display: flex;
    justify-content: center;
    margin-bottom: 60px;
    animation: slideUp 0.8s ease-out 0.1s both;
}

@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.search-container {
    display: flex;
    gap: 8px;
    width: 100%;
    max-width: 500px;
    position: relative;
    align-items: stretch;
    padding: 0;
}

.search-input {
    flex: 1;
    min-width: 0;
    padding: 16px 20px 16px 24px;
    padding-right: 45px;
    border: none;
    border-radius: 50px;
    font-size: 1rem;
    background: rgba(255, 255, 255, 0.95);
    color: #333;
    transition: all 0.3s ease;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.search-input:focus {
    outline: none;
    background: white;
    box-shadow: 0 12px 48px rgba(102, 126, 234, 0.4);
    transform: scale(1.02);
}

.search-input::placeholder {
    color: #999;
}

.clear-icon {
    position: absolute;
    right: 75px;
    top: 50%;
    transform: translateY(-50%);
    color: #999;
    cursor: pointer;
    font-size: 1.2rem;
    transition: color 0.2s ease;
    user-select: none;
    z-index: 3;
}

.clear-icon:hover {
    color: #666;
}

.search-btn {
    padding: 0;
    border: none;
    border-radius: 50px;
    background: linear-gradient(135deg, #FF6B6B 0%, #FF8E72 50%, #FFA502 100%);
    color: white;
    font-size: 1.3rem;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 8px 32px rgba(255, 107, 107, 0.4);
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 60px;
    height: 56px;
    flex-shrink: 0;
    position: relative;
    overflow: hidden;
}

.search-btn::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    width: 0;
    height: 0;
    background: rgba(255, 255, 255, 0.3);
    border-radius: 50%;
    transform: translate(-50%, -50%);
    transition: width 0.6s, height 0.6s;
}

.search-btn:hover {
    transform: translateY(-3px) scale(1.05);
    box-shadow: 0 14px 56px rgba(255, 107, 107, 0.6);
}

.search-btn:hover::before {
    width: 300px;
    height: 300px;
}

.search-btn:active {
    transform: translateY(-1px) scale(1.02);
}

/* Affichage météo */
.weather-display {
    animation: fadeIn 0.8s ease-out;
}

@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

/* En-tête localisation */
.location-header {
    background: rgba(255, 255, 255, 0.15);
    backdrop-filter: blur(10px);
    border-radius: 20px;
    padding: 40px;
    margin-bottom: 40px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}

.location-main {
    text-align: center;
}

.city-name {
    font-size: 3rem;
    font-weight: 700;
    color: white;
    margin-bottom: 20px;
    text-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

/* Responsive tweaks */
@media (max-width: 768px) {
    .search-container {
        gap: 6px;
        max-width: 95%;
    }

    .search-input {
        padding-right: 40px;
        font-size: 0.95rem;
    }

    .search-btn {
        width: 56px;
        height: 52px;
        font-size: 1.2rem;
    }

    .clear-icon {
        right: 70px;
    }
}

@media (max-width: 600px) {
    .content {
        padding: 30px 12px;
    }

    .header-section {
        margin-bottom: 30px;
    }

    .main-title {
        font-size: 2rem;
    }

    .subtitle {
        font-size: 1rem;
    }

    .search-section {
        margin-bottom: 40px;
    }

    .search-container {
        gap: 5px;
        max-width: 100%;
    }

    .search-input {
        padding: 13px 16px 13px 20px;
        padding-right: 38px;
        font-size: 0.9rem;
        border-radius: 25px;
    }

    .search-btn {
        width: 50px;
        height: 48px;
        font-size: 1.1rem;
        flex-shrink: 0;
    }

    .clear-icon {
        right: 65px;
        font-size: 1rem;
    }
}

@media (max-width: 480px) {
    .content {
        padding: 25px 10px;
    }

    .header-section {
        margin-bottom: 25px;
    }

    .main-title {
        font-size: 1.6rem;
    }

    .subtitle {
        font-size: 0.9rem;
    }

    .search-section {
        margin-bottom: 30px;
    }

    .search-container {
        gap: 4px;
        max-width: 100%;
    }

    .search-input {
        padding: 12px 12px 12px 18px;
        padding-right: 35px;
        font-size: 0.85rem;
        border-radius: 22px;
    }

    .search-btn {
        width: 48px;
        height: 46px;
        font-size: 1rem;
    }

    .clear-icon {
        right: 62px;
        font-size: 0.95rem;
    }
}

@media (max-width: 380px) {
    .content {
        padding: 20px 8px;
    }

    .main-title {
        font-size: 1.4rem;
    }

    .search-container {
        gap: 3px;
    }

    .search-input {
        padding: 11px 10px 11px 16px;
        padding-right: 33px;
        font-size: 0.8rem;
        border-radius: 20px;
    }

    .search-btn {
        width: 46px;
        height: 44px;
        font-size: 0.95rem;
    }

    .clear-icon {
        right: 60px;
        font-size: 0.9rem;
    }
}

/* Location details */
.location-details {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 40px;
    flex-wrap: wrap;
}

.detail-item {
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.detail-label {
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.7);
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.detail-value {
    font-size: 1.3rem;
    color: white;
    font-weight: 600;
}

/* Message d'erreur personnalisé */
.error-container {
    position: fixed;
    top: 30px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 1000;
    max-width: 500px;
    width: 90%;
    animation: errorBounce 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

@keyframes errorBounce {
    0% {
        opacity: 0;
        transform: translateX(-50%) translateY(-30px) scale(0.8);
    }
    70% {
        transform: translateX(-50%) translateY(10px) scale(1.05);
    }
    100% {
        opacity: 1;
        transform: translateX(-50%) translateY(0) scale(1);
    }
}

.error-content {
    background: linear-gradient(135deg, rgba(255, 107, 107, 0.95) 0%, rgba(255, 60, 80, 0.95) 100%);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 20px 24px;
    display: flex;
    align-items: center;
    gap: 16px;
    box-shadow: 0 12px 48px rgba(255, 107, 107, 0.4), 0 0 0 1px rgba(255, 255, 255, 0.2) inset;
    border: 1px solid rgba(255, 255, 255, 0.3);
    position: relative;
    overflow: hidden;
}

.error-content::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px;
    background: linear-gradient(90deg, #FF6B6B, #FF8E72, #FFA502);
}

.error-icon {
    font-size: 2rem;
    animation: shake 0.5s ease-in-out infinite;
    flex-shrink: 0;
}

@keyframes shake {
    0%, 100% { transform: rotate(0deg); }
    25% { transform: rotate(-10deg); }
    75% { transform: rotate(10deg); }
}

.error-text {
    flex: 1;
    color: white;
}

.error-title {
    font-size: 1.1rem;
    font-weight: 700;
    margin-bottom: 4px;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.error-message {
    font-size: 0.95rem;
    opacity: 0.95;
    font-weight: 300;
    line-height: 1.4;
}

.error-close {
    background: rgba(255, 255, 255, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: white;
    width: 32px;
    height: 32px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 1.2rem;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
    flex-shrink: 0;
}

.error-close:hover {
    background: rgba(255, 255, 255, 0.35);
    transform: rotate(90deg) scale(1.1);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.error-close:active {
    transform: rotate(90deg) scale(0.95);
}

.error-loader {
    position: absolute;
    bottom: 0;
    left: 0;
    height: 2px;
    background: rgba(255, 255, 255, 0.5);
    animation: errorTimeout 5s linear forwards;
    border-radius: 10px;
}

@keyframes errorTimeout {
    from { width: 100%; }
    to { width: 0%; }
}

.error-slide-enter-active {
    animation: errorBounce 0.6s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.error-slide-leave-active {
    animation: errorFadeOut 0.4s ease-in;
}

@keyframes errorFadeOut {
    from {
        opacity: 1;
        transform: translateX(-50%) translateY(0) scale(1);
    }
    to {
        opacity: 0;
        transform: translateX(-50%) translateY(-20px) scale(0.9);
    }
}

/* Grille de cards */
.weather-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 20px;
    margin-bottom: 40px;
}

/* Cards générale */
.weather-card {
    background: rgba(255, 255, 255, 0.15);
    backdrop-filter: blur(10px);
    border-radius: 16px;
    padding: 24px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    position: relative;
    overflow: hidden;
}

.weather-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
    transition: left 0.5s;
}

.weather-card:hover {
    transform: translateY(-8px) scale(1.02);
    box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
    border-color: rgba(255, 255, 255, 0.4);
}

.weather-card:hover::before {
    left: 100%;
}

.card-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 16px;
    position: relative;
    z-index: 1;
}

.card-icon {
    font-size: 2rem;
    display: inline-block;
}

.card-title {
    font-size: 1rem;
    font-weight: 600;
    color: white;
    text-transform: uppercase;
    letter-spacing: 1px;
}

.card-value {
    font-size: 2.5rem;
    font-weight: 600;
    color: white;
    margin-bottom: 8px;
    text-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card-detail {
    font-size: 0.95rem;
    color: rgba(255, 255, 255, 0.85);
    font-weight: 300;
}

.capitalize {
    text-transform: capitalize;
}

/* Cards individuelles avec couleurs uniques */
.card-temperature {
    background: linear-gradient(135deg, rgba(255, 107, 107, 0.3) 0%, rgba(255, 155, 100, 0.3) 100%);
    border: 1px solid rgba(255, 155, 100, 0.4);
}

.card-conditions {
    background: linear-gradient(135deg, rgba(100, 200, 255, 0.3) 0%, rgba(100, 150, 255, 0.3) 100%);
    border: 1px solid rgba(100, 200, 255, 0.4);
}

.card-humidity {
    background: linear-gradient(135deg, rgba(100, 255, 200, 0.3) 0%, rgba(150, 200, 255, 0.3) 100%);
    border: 1px solid rgba(100, 255, 200, 0.4);
}

.card-wind {
    background: linear-gradient(135deg, rgba(255, 200, 100, 0.3) 0%, rgba(255, 150, 150, 0.3) 100%);
    border: 1px solid rgba(255, 200, 100, 0.4);
}

.card-pressure {
    background: linear-gradient(135deg, rgba(200, 100, 255, 0.3) 0%, rgba(150, 100, 255, 0.3) 100%);
    border: 1px solid rgba(200, 100, 255, 0.4);
}

.card-visibility {
    background: linear-gradient(135deg, rgba(255, 255, 100, 0.3) 0%, rgba(255, 200, 100, 0.3) 100%);
    border: 1px solid rgba(255, 255, 100, 0.4);
}

.card-sun {
    background: linear-gradient(135deg, rgba(255, 200, 50, 0.3) 0%, rgba(255, 150, 50, 0.3) 100%);
    border: 1px solid rgba(255, 200, 50, 0.4);
}

.card-clouds {
    background: linear-gradient(135deg, rgba(180, 200, 255, 0.3) 0%, rgba(200, 200, 220, 0.3) 100%);
    border: 1px solid rgba(180, 200, 255, 0.4);
}

/* Barres de progression */
.humidity-bar, .clouds-bar {
    width: 100%;
    height: 8px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 10px;
    overflow: hidden;
    margin-top: 12px;
}

.humidity-fill, .clouds-fill {
    height: 100%;
    background: linear-gradient(90deg, #4fb3d9, #1abc9c);
    border-radius: 10px;
    transition: width 0.3s ease;
}

/* Lever/Coucher du soleil */
.sun-times {
    display: flex;
    justify-content: space-around;
    gap: 16px;
}

.sun-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
}

.sun-label {
    font-size: 0.85rem;
    color: rgba(255, 255, 255, 0.7);
    text-transform: uppercase;
    font-weight: 500;
}

.sun-value {
    font-size: 1.3rem;
    font-weight: 700;
    color: white;
}

/* Message vide */
.no-data {
    text-align: center;
    padding: 20px 20px;
}

.empty-icon {
    font-size: 4rem;
    display: block;
    margin-bottom: 20px;
    animation: float 3s ease-in-out infinite;
}

.no-data p {
    font-size: 1.5rem;
    color: white;
    font-weight: 300;
}

/* Copyright */
.copyright {
    text-align: center;
    margin-top: 1.5rem;
    padding-top: 1.5rem;
    border-top: 1px solid rgba(255, 255, 255, 0.3);
}

.footer-text {
    color: rgba(255, 255, 255, 0.8);
    font-size: clamp(0.8rem, 2.5vw, 0.95rem);
    text-align: center;
    margin: 0;
    font-weight: 500;
    transition: color 0.3s ease;
}

</style>

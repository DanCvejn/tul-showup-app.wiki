# Osobní Diář s Fotkami - React Native

Mobilní aplikace pro vedení osobního deníku s podporou fotografií, vytvořená v React Native.

## 📋 Obsah

- [Popis projektu](#popis-projektu)
- [Funkce aplikace](#funkce-aplikace)
- [Technologie](#technologie)
- [Instalace](#instalace)
- [Struktura projektu](#struktura-projektu)
- [Použité komponenty](#použité-komponenty)
- [Screenshoty](#screenshoty)

## 🎯 Popis projektu

Aplikace umožňuje uživatelům vést osobní deník s možností přidávat textové záznamy, fotografie a organizovat své vzpomínky. Každý záznam obsahuje nadpis, datum, popisek a libovolný počet fotografií.

## ✨ Funkce aplikace

### Hlavní obrazovka
- Zobrazení všech záznamů v přehledném seznamu
- Náhled prvních 3 fotografií u každého záznamu
- Indikátor počtu fotografií
- Možnost smazání záznamu
- Floating Action Button pro vytvoření nového záznamu

### Vytvoření záznamu
- **Nadpis** - textový vstup pro název záznamu
- **Datum** - výběr data pomocí DatePicker
- **Popisek** - víceřádkový textový vstup pro delší popis
- **Fotografie** - možnost přidat více fotografií z galerie
- Náhled vybraných fotografií s možností odstranění

### Detail záznamu
- Zobrazení kompletního záznamu
- Fotografie v plné velikosti
- Informace o počtu fotografií a znaků
- Možnost smazání záznamu s potvrzovacím dialogem

## 🛠 Technologie

### Core
- **React Native** - framework pro vývoj mobilních aplikací
- **TypeScript** - typová bezpečnost

### UI Komponenty
- **React Native Paper** - Material Design komponenty (FAB)
- **React Native Vector Icons** - Material Icons

### Funkcionalita
- **@react-native-community/datetimepicker** - výběr data
- **react-native-image-picker** - výběr fotografií z galerie
- **React Navigation** - navigace mezi obrazovkami (připraveno)

### Layout
- **Flexbox** - responzivní layout
- **FlatList** - optimalizované zobrazení seznamu
- **ScrollView** - scrollovatelný obsah

## 📦 Instalace

### Prerekvizity
```bash
Node.js >= 16
npm nebo yarn
React Native CLI
Android Studio / Xcode
```

### Kroky instalace

1. **Klonování repozitáře**
```bash
git clone https://github.com/your-username/personal-diary-app.git
cd personal-diary-app
```

2. **Instalace závislostí**
```bash
npm install
```

3. **Instalace specifických balíčků**
```bash
npm install react-native-image-picker
npm install @react-native-community/datetimepicker
npm install react-native-vector-icons
npm install react-native-paper
```

4. **iOS Setup**
```bash
cd ios
pod install
cd ..
```

Přidat do `ios/YourApp/Info.plist`:
```xml
<key>NSPhotoLibraryUsageDescription</key>
<string>Aplikace potřebuje přístup k fotkám</string>
<key>NSCameraUsageDescription</key>
<string>Aplikace potřebuje přístup ke kameře</string>
```

5. **Android Setup**

Přidat do `android/app/src/main/AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.CAMERA" />
```

6. **Spuštění aplikace**
```bash
# Android
npx react-native run-android

# iOS
npx react-native run-ios
```

## 📁 Struktura projektu
```
personal-diary-app/
├── src/
│   ├── components/
│   │   ├── EntryModal.tsx       # Modal pro vytvoření záznamu
│   │   ├── EntryList.tsx        # Seznam záznamů
│   │   └── DetailModal.tsx      # Detail záznamu
│   ├── screens/
│   │   └── HomeScreen.tsx       # Hlavní obrazovka
│   ├── types/
│   │   └── index.ts             # TypeScript typy
│   └── App.tsx                  # Root komponenta
├── android/                     # Android projekt
├── ios/                         # iOS projekt
├── package.json
└── tsconfig.json
```

## 🧩 Použité komponenty

### EntryModal
Modal pro vytvoření nového záznamu s formulářem.

**Props:**
- `visible: boolean` - viditelnost modalu
- `onClose: () => void` - callback pro zavření
- `onSave: (entry: EntryData) => void` - callback pro uložení

**Funkce:**
- Validace nadpisu
- Výběr data
- Víceřádkový textový vstup
- Výběr více fotografií
- Náhled fotografií s možností odstranění

### EntryList
Komponenta pro zobrazení seznamu záznamů.

**Props:**
- `entries: Entry[]` - pole záznamů
- `onEntryPress: (entry: Entry) => void` - callback pro kliknutí na záznam
- `onDeleteEntry?: (id: string) => void` - callback pro smazání

**Funkce:**
- FlatList pro optimalizovaný výkon
- Náhled prvních 3 fotografií
- Indikátor dalších fotografií
- Formátování data
- Empty state

### DetailModal
Modal pro zobrazení detailu záznamu.

**Props:**
- `visible: boolean` - viditelnost modalu
- `entry: Entry | null` - detail záznamu
- `onClose: () => void` - callback pro zavření
- `onDelete?: (id: string) => void` - callback pro smazání

**Funkce:**
- Zobrazení fotografií v plné velikosti
- Potvrzovací dialog pro smazání
- Informace o záznamu
- Formátování data

## 📝 Datové typy
```typescript
interface Entry {
  id: string;
  title: string;
  description: string;
  date: string; // ISO format
  images: string[]; // URI cesty k obrázkům
}

interface EntryData {
  title: string;
  description: string;
  date: string;
  images: string[];
}
```

## 🎨 Styling

- **Material Design** principy
- **Flexbox** pro responzivní layout
- **Shadow/Elevation** pro hloubku
- **Rounded corners** pro moderní vzhled
- **Color scheme:**
  - Primary: `#2196F3` (modrá)
  - Error: `#f44336` (červená)
  - Text: `#333` (tmavě šedá)
  - Secondary text: `#666` (středně šedá)

## 🔄 State Management

Aplikace používá React Hooks:
- `useState` - lokální state komponent
- `useLayoutEffect` - pro skrytí tab baru (připraveno)

Pro složitější aplikace lze integrovat:
- Redux Toolkit
- Zustand
- Context API

## 💾 Persistence (připraveno pro implementaci)

Pro uložení dat lze použít:

### AsyncStorage
```bash
npm install @react-native-async-storage/async-storage
```
```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Uložení
await AsyncStorage.setItem('entries', JSON.stringify(entries));

// Načtení
const stored = await AsyncStorage.getItem('entries');
const entries = stored ? JSON.parse(stored) : [];
```

### Realm
Pro složitější databázové operace.

## 🚀 Možná rozšíření

- [ ] **AsyncStorage** - persistence dat
- [ ] **SharedPreferences** - nastavení aplikace
- [ ] **Dark mode** - tmavý režim
- [ ] **Vyhledávání** - fulltextové vyhledávání v záznamech
- [ ] **Kategorie** - organizace záznamů do kategorií
- [ ] **Export** - export záznamů do PDF/JSON
- [ ] **Sdílení** - sdílení záznamů
- [ ] **Biometrická autentizace** - ochrana soukromí
- [ ] **Cloud sync** - synchronizace mezi zařízeními
- [ ] **Kameru** - pořízení fotografie přímo z aplikace
- [ ] **Filtry** - filtrování podle data/kategorie
- [ ] **Editace** - možnost upravit existující záznamy

## 🐛 Troubleshooting

### Image picker nefunguje
```bash
# Zkontroluj oprávnění v AndroidManifest.xml / Info.plist
# Restartuj Metro bundler
npx react-native start --reset-cache
```

### Build fails na iOS
```bash
cd ios
pod deintegrate
pod install
cd ..
```

### TypeScript errors
```bash
# Vygeneruj typové definice
npx react-native codegen
```

## 📄 Licence

MIT License

## 👨‍💻 Autor

Dan - Student projekt

## 🙏 Acknowledgments

- React Native komunita
- Material Design guidelines
- React Native Paper
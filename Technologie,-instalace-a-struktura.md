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

5. **Spuštění aplikace**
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
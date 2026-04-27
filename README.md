# دلة (Dallah) - Arabic Coffee Roasting Profile Sharer

An open-source web platform for sharing roasting profiles specifically optimized for Qahwa Arabiyya (Arabic coffee), similar to Roast.World but tailored for Gulf coffee traditions.

## 🎯 Purpose

Specialty Arabic coffee (Saudi Khawlani, Yemeni Mocha, Jordanian cardamom blends) is gaining global interest. Home roasters lack shared profiles for air roasters (FreshRoast) and drum roasters (Gene Cafe) optimized for light-roast Khaleeji coffee (blonde/شقراء).

## ✨ Features

- **Profile Management**: Create, save, and share roasting profiles
- **Bean Origin Tracking**: Khawlani (Saudi), Yemeni Mocha, Jordanian, Ethiopian, Brazilian
- **Roast Level Selection**: Blonde (شقراء), Light, Medium, Dark
- **Roaster Type Support**: Air Roast (FreshRoast), Drum Roaster (Gene Cafe), others
- **Spice Ratios**: Cardamom, Saffron, Cloves measurements per 100g
- **Curve Visualization**: Interactive D3.js-style charts for roasting curves
- **XML Export**: Artisan Software compatible XML format
- **Local Storage**: Profiles saved locally on device

## 🛠 Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Charting**: Chart.js
- **Storage**: localStorage (client-side)
- **UI Framework**: Bootstrap 5
- **Font**: Amiri (Arabic typography)
- **Export Format**: XML (Artisan Software compatible)

## 🚀 Usage

### Running the Application

Simply open `index.html` in a modern web browser. No server required!

```bash
# Option 1: Direct file open
open index.html

# Option 2: Local server
python -m http.server 8000
# Then visit http://localhost:8000
```

### Using the Platform

1. **Create Profile**: Fill in the profile form with roasting parameters
2. **Add Details**: Specify bean origin, roast level, roaster type
3. **Set Parameters**: Enter max temperature, duration, spice ratios
4. **Save**: Click "حفظ الملف" to save locally
5. **View**: Click "عرض" to see the roasting curve chart
6. **Export**: Download XML file compatible with Artisan Software

## 🌍 Target Regions

- Saudi Arabia (Khawlani coffee)
- UAE (Modern coffee culture)
- Jordan (Cardamom blends)

## 🤝 Contributing

This project welcomes contributions from:
- Coffee enthusiasts (roast profiles)
- Frontend developers (curve visualization with D3.js)
- IoT developers (connectors for roasting machines)
- Data scientists (profile optimization algorithms)

## 📊 Roast Curve Format

The platform generates realistic roast curve data with:
- Time-temperature data points
- First crack simulation
- Artisan Software XML export compatibility

## 🔮 Future Enhancements

- [ ] Cloud storage backend
- [ ] User authentication
- [ ] Social sharing features
- [ ] Profile rating system
- [ ] Machine learning for profile recommendations
- [ ] IoT integration with roasting machines
- [ ] Mobile app version
- [ ] Multi-language support
- [ ] Advanced curve editing tools
- [ ] Community forums

## 📄 License

MIT License - Open source for coffee enthusiasts

## 🎨 Customization

### Adding New Bean Origins

To add new bean origins, modify the bean origin selector in `index.html`:

```html
<option value="colombian">كولومبي</option>
<option value="kenyan">كيني</option>
```

And update the `getBeanName()` function accordingly.

### Custom Roast Curve Generation

Modify the `generateRoastCurve()` function to implement different curve algorithms:

```javascript
function generateRoastCurve(duration, maxTemp) {
    // Your custom curve generation logic
}
```

## ☕ Arabic Coffee Culture

This platform respects traditional Arabic coffee preparation:
- Light roasts (blonde/شقراء) preferred in Gulf
- Cardamom (هيل) as primary spice
- Saffron (زعفران) for special occasions
- Cloves (قرنفل) for depth of flavor
- Traditional serving in Dallah (دلة)

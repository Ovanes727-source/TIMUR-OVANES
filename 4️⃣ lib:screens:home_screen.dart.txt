import 'package:flutter/material.dart';
import '../services/tts_service.dart';
import '../services/ocr_service.dart';
import '../services/translate_service.dart';
import '../utils/media_projection.dart';

class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  final TtsService ttsService = TtsService();
  final OcrService ocrService = OcrService();
  final TranslateService translateService = TranslateService();

  String translatedText = '';
  double rate = 0.5;
  double pitch = 1.0;
  String selectedLanguage = 'ru';

  void _processScreen() async {
    bool permission = await MediaProjectionUtil.requestPermission(context);
    if (!permission) return;

    String text = await ocrService.captureAndExtractText();
    String translation = await translateService.translate(text, targetLang: selectedLanguage);
    setState(() {
      translatedText = translation;
    });

    ttsService.setRate(rate);
    ttsService.setPitch(pitch);
    ttsService.speak(translation);
  }

  void _openSettings() {
    showDialog(
      context: context,
      builder: (_) => AlertDialog(
        title: Text('Настройки TTS'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('Скорость речи'),
            Slider(
              min: 0.1,
              max: 1.5,
              value: rate,
              onChanged: (val) {
                setState(() { rate = val; });
              },
            ),
            Text('Тембр голоса'),
            Slider(
              min: 0.5,
              max: 2.0,
              value: pitch,
              onChanged: (val) {
                setState(() { pitch = val; });
              },
            ),
            SizedBox(height: 10),
            Text('Язык перевода'),
            DropdownButton<String>(
              value: selectedLanguage,
              items: [
                DropdownMenuItem(child: Text('Русский'), value: 'ru'),
                DropdownMenuItem(child: Text('Английский'), value: 'en'),
                DropdownMenuItem(child: Text('Французский'), value: 'fr'),
              ],
              onChanged: (val) {
                setState(() { selectedLanguage = val!; });
              },
            ),
          ],
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: Text('Закрыть'))
        ],
      ),
    );
  }

  Widget _buildWall() {
    return GridView.builder(
      padding: EdgeInsets.zero,
      gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 4),
      itemCount: 32,
      itemBuilder: (_, index) {
        return Container(
          margin: EdgeInsets.all(2),
          color: Colors.primaries[index % Colors.primaries.length].withOpacity(0.4),
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Главное меню'),
        actions: [
          IconButton(icon: Icon(Icons.settings), onPressed: _openSettings)
        ],
      ),
      body: Stack(
        children: [
          _buildWall(),
          Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                ElevatedButton(
                  onPressed: _processScreen,
                  child: Text('Включить перевод'),
                ),
                SizedBox(height: 20),
                Container(
                  padding: EdgeInsets.all(12),
                  color: Colors.white70,
                  child: Text(
                    translatedText,
                    textAlign: TextAlign.center,
                    style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
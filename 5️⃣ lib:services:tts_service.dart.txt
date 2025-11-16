import 'package:flutter_tts/flutter_tts.dart';

class TtsService {
  final FlutterTts _flutterTts = FlutterTts();
  double _rate = 0.5;
  double _pitch = 1.0;

  void setRate(double rate) { _rate = rate; }
  void setPitch(double pitch) { _pitch = pitch; }

  Future<void> speak(String text) async {
    await _flutterTts.setSpeechRate(_rate);
    await _flutterTts.setPitch(_pitch);
    await _flutterTts.speak(text);
  }
}
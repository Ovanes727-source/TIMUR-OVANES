import 'dart:convert';
import 'package:http/http.dart' as http;

class TranslateService {
  Future<String> translate(String text, {String targetLang = 'ru'}) async {
    final apiKey = 'YOUR_GOOGLE_TRANSLATE_API_KEY';
    final url = 'https://translation.googleapis.com/language/translate/v2?key=$apiKey';
    final response = await http.post(Uri.parse(url),
        headers: {"Content-Type": "application/json"},
        body: jsonEncode({
          "q": text,
          "target": targetLang,
          "format": "text"
        }));

    if (response.statusCode == 200) {
      final data = jsonDecode(response.body);
      return data['data']['translations'][0]['translatedText'];
    } else {
      return "Ошибка перевода";
    }
  }
}
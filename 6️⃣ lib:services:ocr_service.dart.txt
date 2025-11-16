import 'package:google_mlkit_text_recognition/google_mlkit_text_recognition.dart';
import '../utils/media_projection.dart';

class OcrService {
  final textRecognizer = TextRecognizer();

  Future<String> captureAndExtractText() async {
    final image = await MediaProjectionUtil.captureImage();
    if (image == null) return '';
    final inputImage = InputImage.fromBytes(
      bytes: image.bytes,
      inputImageData: InputImageData(
        size: image.size,
        imageRotation: InputImageRotation.rotation0deg,
        inputImageFormat: InputImageFormat.bgra8888,
        planeData: [InputImagePlaneMetadata(bytesPerRow: image.bytesPerRow)],
      ),
    );

    final recognizedText = await textRecognizer.processImage(inputImage);
    return recognizedText.text;
  }
}
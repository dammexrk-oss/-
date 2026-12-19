# -import 'dart:async';
import 'dart:math';
import 'package:flutter/material.dart';
import 'home_screen.dart';

class SplashScreen extends StatefulWidget {
  const SplashScreen({super.key});

  @override
  State<SplashScreen> createState() => _SplashScreenState();
}

class _SplashScreenState extends State<SplashScreen> {
  @override
  void initState() {
    super.initState();
    Timer(const Duration(seconds: 3), () {
      if (mounted) {
        Navigator.of(context).pushReplacement(
          MaterialPageRoute(builder: (_) => const HomeScreen()),
        );
      }
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.white,
      body: CustomPaint(
        painter: _NierSplashPainter(),
        child: const SizedBox.expand(),
      ),
    );
  }
}

class _NierSplashPainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final w = size.width;
    final h = size.height;

    // Фон: белый сверху, серый туман снизу
    final bgPaint = Paint()
      ..shader = const LinearGradient(
        begin: Alignment.topCenter,
        end: Alignment.bottomCenter,
        colors: [Colors.white, Color(0xFFE8E8E8), Color(0xFF9A9A9A)],
        stops: [0.0, 0.55, 0.72],
      ).createShader(Rect.fromLTWH(0, 0, w, h));
    canvas.drawRect(Rect.fromLTWH(0, 0, w, h), bgPaint);

    // Горизонт / туман
    final fogPaint = Paint()..color = const Color(0xFFBDBDBD).withOpacity(0.5);
    canvas.drawRect(Rect.fromLTWH(0, h * 0.62, w, h * 0.12), fogPaint);

    // Две фигуры (силуэты)
    _drawFigure(canvas, Offset(w * 0.32, h * 0.52), 1.0, true);
    _drawFigure(canvas, Offset(w * 0.68, h * 0.54), 0.85, false);

    // Меч у левой фигуры
    _drawSword(canvas, Offset(w * 0.30, h * 0.66), w * 0.22);

    // Трава внизу (линии)
    _drawGrass(canvas, w, h);

    // Текст
    final tp = TextPainter(
      text: const TextSpan(
        text: 'MUSIC',
        style: TextStyle(
          color: Colors.black87,
          fontSize: 28,
          letterSpacing: 8,
          fontWeight: FontWeight.w300,
        ),
      ),
      textDirection: TextDirection.ltr,
    )..layout();
    tp.paint(canvas, Offset((w - tp.width) / 2, h * 0.82));
  }

  void _drawFigure(Canvas canvas, Offset center, double scale, bool left) {
    final paint = Paint()..color = const Color(0xFF1A1A1A);
    final skin = Paint()..color = const Color(0xFF6B6B6B);

    final headR = 28 * scale;
    // Голова
    canvas.drawCircle(center.translate(0, -110 * scale), headR, skin);
    // Волосы (полукруг сверху)
    final hairPath = Path()
      ..addArc(
        Rect.fromCircle(center: center.translate(0, -115 * scale), radius: headR * 1.05),
        pi,
        pi,
      );
    canvas.drawPath(hairPath, paint);

    // Тело (вытянутый силуэт)
    final bodyPath = Path()
      ..moveTo(center.dx - 40 * scale, center.dy - 75 * scale)
      ..lineTo(center.dx + 40 * scale, center.dy - 75 * scale)
      ..lineTo(center.dx + 30 * scale, center.dy + 120 * scale)
      ..lineTo(center.dx - 30 * scale, center.dy + 120 * scale)
      ..close();
    canvas.drawPath(bodyPath, paint);

    // Ноги
    canvas.drawRect(
      Rect.fromLTWH(center.dx - 25 * scale, center.dy + 120 * scale,
          18 * scale, 80 * scale),
      paint,
    );
    canvas.drawRect(
      Rect.fromLTWH(center.dx + 7 * scale, center.dy + 120 * scale,
          18 * scale, 80 * scale),
      paint,
    );
  }

  void _drawSword(Canvas canvas, Offset start, double length) {
    final paint = Paint()
      ..color = const Color(0xFF3A3A3A)
      ..strokeWidth = 4
      ..style = PaintingStyle.stroke;
    final end = start.translate(-length * 0.7, length * 0.5);
    canvas.drawLine(start, end, paint);
    // Гарда
    canvas.drawLine(
      start.translate(8, -8),
      start.translate(-8, 8),
      Paint()
        ..color = const Color(0xFF3A3A3A)
        ..strokeWidth = 3,
    );
  }

  void _drawGrass(Canvas canvas, double w, double h) {
    final paint = Paint()
      ..color = const Color(0xFF2A2A2A)
      ..strokeWidth = 1.2;
    final rnd = Random(42);
    for (int i = 0; i < 220; i++) {
      final x = rnd.nextDouble() * w;
      final baseY = h * (0.72 + rnd.nextDouble() * 0.05);
      final bladeH = 30 + rnd.nextDouble() * 70;
      final lean = (rnd.nextDouble() - 0.5) * 25;
      final path = Path()
        ..moveTo(x, baseY)
        ..quadraticBezierTo(x + lean * 0.5, baseY - bladeH * 0.5,
            x + lean, baseY - bladeH);
      canvas.drawPath(path, paint);
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

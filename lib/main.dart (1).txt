import 'dart:convert';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:intl/intl.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:timezone/data/latest_all.dart' as tz;
import 'package:timezone/timezone.dart' as tz;

import 'firebase_options.dart';

final FlutterLocalNotificationsPlugin notificationsPlugin =
    FlutterLocalNotificationsPlugin();

Future<void> initNotifications() async {
  tz.initializeTimeZones();
  try {
    tz.setLocalLocation(tz.getLocation('Asia/Dhaka'));
  } catch (_) {}

  const androidSettings = AndroidInitializationSettings('@mipmap/ic_launcher');
  const initSettings = InitializationSettings(android: androidSettings);
  await notificationsPlugin.initialize(initSettings);

  final androidImpl = notificationsPlugin
      .resolvePlatformSpecificImplementation<
          AndroidFlutterLocalNotificationsPlugin>();
  await androidImpl?.requestNotificationsPermission();
  await androidImpl?.requestExactAlarmsPermission();
}

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  await initNotifications();
  runApp(const RecoveryPulseApp());
}

class RecoveryPulseApp extends StatelessWidget {
  const RecoveryPulseApp({super.key});

  @override
  Widget build(BuildContext context) {
    final baseTheme = ThemeData.dark(useMaterial3: true);
    return MaterialApp(
      title: 'RecoveryPulse',
      debugShowCheckedModeBanner: false,
      theme: baseTheme.copyWith(
        scaffoldBackgroundColor: const Color(0xFF070B14),
        colorScheme: const ColorScheme.dark(
          primary: Color(0xFF22E58B),
          secondary: Color(0xFF38BDF8),
          surface: Color(0xFF101829),
          error: Color(0xFFFF5C7A),
        ),
        textTheme: GoogleFonts.hindSiliguriTextTheme(baseTheme.textTheme).apply(
          bodyColor: const Color(0xFFEAF2FF),
          displayColor: const Color(0xFFEAF2FF),
        ),
      ),
      home: const DashboardScreen(),
    );
  }
}

class TaskModel {
  final String id;
  final String title;
  final String? alarmAt;
  final int? durationMin;
  final String status;
  final String category;

  TaskModel({
    required this.id,
    required this.title,
    this.alarmAt,
    this.durationMin,
    this.status = 'pending',
    this.category = 'Control',
  });

  bool get isTimed => alarmAt != null && alarmAt!.trim().isNotEmpty;

  factory TaskModel.fromMap(Map<String, dynamic> map, String docId) {
    return TaskModel(
      id: (map['id'] ?? docId).toString(),
      title: (map['title'] ?? 'Untitled Task').toString(),
      alarmAt: map['alarmAt']?.toString(),
      durationMin: map['durationMin'] is int
          ? map['durationMin'] as int
          : int.tryParse(map['durationMin']?.toString() ?? ''),
      status: (map['status'] ?? 'pending').toString(),
      category: (map['category'] ?? 'Control').toString(),
    );
  }

  Map<String, dynamic> toMap() => {
        'id': id,
        'title': title,
        'alarmAt': alarmAt,
        'durationMin': durationMin,
        'status': status,
        'category': category,
        'updatedAt': DateTime.now().toIso8601String(),
      };
}

class DashboardScreen extends StatefulWidget {
  const DashboardScreen({super.key});

  @override
  State<DashboardScreen> createState() => _DashboardScreenState();
}

class _DashboardScreenState extends State<DashboardScreen> {
  final FirebaseAuth _auth = FirebaseAuth.instance;
  final FirebaseFirestore _db = FirebaseFirestore.instance;

  String? _uid;
  String _connStatus = 'Firebase কানেক্ট হচ্ছে...';
  String _filter = 'all';
  List<TaskModel> _latestTasks = [];

  @override
  void initState() {
    super.initState();
    _db.settings = const Settings(persistenceEnabled: true);
    _signIn();
  }

  Future<void> _signIn() async {
    try {
      final cred = await _auth.signInAnonymously();
      final uid = cred.user?.uid;
      if (uid != null && uid.isNotEmpty) {
        setState(() {
          _uid = uid;
          _connStatus = 'Live Sync • ${uid.substring(0, 6)}';
        });
        return;
      }
    } catch (_) {}

    final prefs = await SharedPreferences.getInstance();
    var savedUid = prefs.getString('recovery_uid');
    if (savedUid == null || savedUid.isEmpty) {
      savedUid = 'local_${DateTime.now().millisecondsSinceEpoch}';
      await prefs.setString('recovery_uid', savedUid);
    }
    setState(() {
      _uid = savedUid;
      _connStatus = 'Local Fallback • ${savedUid!.substring(0, 10)}';
    });
  }

  int _notifId(String key) => key.hashCode.abs() % 100000000;

  Future<void> _scheduleTimedAlarms(List<TaskModel> tasks) async {
    final now = DateTime.now();
    for (final t in tasks) {
      final baseId = _notifId(t.id);
      if (t.status == 'done' || !t.isTimed) {
        await notificationsPlugin.cancel(baseId);
        await notificationsPlugin.cancel(baseId + 500000);
        continue;
      }

      DateTime? target;
      try {
        target = DateTime.parse(t.alarmAt!);
      } catch (_) {
        target = null;
      }
      if (target == null || target.isBefore(now)) continue;

      const androidDetails = AndroidNotificationDetails(
        'recovery_pulse_alarms',
        'Task Alarms',
        channelDescription: 'Timed recovery task alarms and follow-up alerts',
        importance: Importance.max,
        priority: Priority.high,
        playSound: true,
        enableVibration: true,
      );
      const details = NotificationDetails(android: androidDetails);

      await notificationsPlugin.zonedSchedule(
        baseId,
        '⏰ টাস্ক শুরু: ${t.title}',
        t.durationMin != null
            ? '${t.durationMin} মিনিটের স্লট — এখনই শুরু করো!'
            : 'নির্ধারিত সময় হয়েছে।',
        tz.TZDateTime.from(target, tz.local),
        details,
        androidScheduleMode: AndroidScheduleMode.exactAllowWhileIdle,
        uiLocalNotificationDateInterpretation:
            UILocalNotificationDateInterpretation.absoluteTime,
      );

      final followUp = target.add(const Duration(minutes: 15));
      if (followUp.isAfter(now)) {
        await notificationsPlugin.zonedSchedule(
          baseId + 500000,
          '⚠️ সতর্কতা: টাস্ক পেন্ডিং',
          '"${t.title}" এখনো ডান হয়নি — কন্টিনিউ করছো কি?',
          tz.TZDateTime.from(followUp, tz.local),
          details,
          androidScheduleMode: AndroidScheduleMode.exactAllowWhileIdle,
          uiLocalNotificationDateInterpretation:
              UILocalNotificationDateInterpretation.absoluteTime,
        );
      }
    }
  }

  Future<void> _updateStatus(TaskModel t, String status) async {
    if (_uid == null) return;
    await _db
        .collection('users')
        .doc(_uid!)
        .collection('tasks')
        .doc(t.id)
        .set({
      'status': status,
      'updatedAt': DateTime.now().toIso8601String(),
    }, SetOptions(merge: true));

    if (status == 'done') {
      final baseId = _notifId(t.id);
      await notificationsPlugin.cancel(baseId);
      await notificationsPlugin.cancel(baseId + 500000);
    }
  }

  Future<void> _showImportSheet() async {
    final controller = TextEditingController();
    await showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      backgroundColor: const Color(0xFF0E1626),
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(24)),
      ),
      builder: (ctx) => Padding(
        padding: EdgeInsets.only(
          left: 20,
          right: 20,
          top: 20,
          bottom: MediaQuery.of(ctx).viewInsets.bottom + 20,
        ),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Text(
              'চ্যাট থেকে Task JSON পেস্ট করুন',
              style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 6),
            const Text(
              'যে টাস্কে alarmAt থাকবে শুধু সেটার অ্যালার্ম ব্যাকগ্রাউন্ডে সেট হবে।',
              style: TextStyle(fontSize: 12, color: Color(0xFF8EA4C8)),
            ),
            const SizedBox(height: 12),
            TextField(
              controller: controller,
              maxLines: 6,
              style: const TextStyle(fontSize: 13),
              decoration: InputDecoration(
                hintText:
                    '{"tasks":[{"id":"d1-1","title":"৩০ মিনিট হাঁটা","category":"Control","durationMin":30,"alarmAt":"2027-01-02T07:30:00"}]}',
                filled: true,
                fillColor: const Color(0xFF070B14),
                border: OutlineInputBorder(
                  borderRadius: BorderRadius.circular(14),
                  borderSide: const BorderSide(color: Color(0xFF233252)),
                ),
              ),
            ),
            const SizedBox(height: 14),
            SizedBox(
              width: double.infinity,
              child: ElevatedButton.icon(
                style: ElevatedButton.styleFrom(
                  backgroundColor: const Color(0xFF22E58B),
                  foregroundColor: const Color(0xFF06130D),
                  padding: const EdgeInsets.symmetric(vertical: 14),
                  shape: RoundedRectangleBorder(
                    borderRadius: BorderRadius.circular(14),
                  ),
                ),
                onPressed: () async {
                  if (_uid == null) return;
                  try {
                    final decoded = jsonDecode(controller.text.trim());
                    final list = (decoded['tasks'] as List<dynamic>? ?? []);
                    final batch = _db.batch();
                    final created = <TaskModel>[];

                    for (var i = 0; i < list.length; i++) {
                      final m = Map<String, dynamic>.from(list[i] as Map);
                      final id = (m['id'] ??
                              't-${DateTime.now().millisecondsSinceEpoch}-$i')
                          .toString();
                      final t = TaskModel.fromMap(m, id);
                      created.add(t);
                      final ref = _db
                          .collection('users')
                          .doc(_uid!)
                          .collection('tasks')
                          .doc(t.id);
                      batch.set(ref, t.toMap(), SetOptions(merge: true));
                    }

                    await batch.commit();
                    await _scheduleTimedAlarms(created);
                    if (ctx.mounted) Navigator.pop(ctx);
                    if (mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(
                          content: Text(
                            '${created.length}টি টাস্ক সেভ ও অ্যালার্ম সেট হয়েছে!',
                          ),
                        ),
                      );
                    }
                  } catch (e) {
                    if (mounted) {
                      ScaffoldMessenger.of(context).showSnackBar(
                        SnackBar(content: Text('JSON ফরম্যাট ভুল: $e')),
                      );
                    }
                  }
                },
                icon: const Icon(Icons.bolt_rounded),
                label: const Text(
                  'সেভ + অ্যালার্ম চালু করুন',
                  style: TextStyle(fontWeight: FontWeight.bold),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }

  Future<void> _copyChatReport() async {
    final done = _latestTasks
        .where((t) => t.status == 'done')
        .map((t) => t.id)
        .toList();
    final missed = _latestTasks
        .where((t) => t.status == 'missed')
        .map((t) => t.id)
        .toList();
    final pending = _latestTasks
        .where((t) => t.status == 'pending')
        .map((t) => t.id)
        .toList();

    final buf = StringBuffer()
      ..writeln('Done: ${done.isEmpty ? "none" : done.join(", ")}')
      ..writeln('Missed: ${missed.isEmpty ? "none" : missed.join(", ")}')
      ..write('Pending: ${pending.isEmpty ? "none" : pending.join(", ")}');

    await Clipboard.setData(ClipboardData(text: buf.toString()));
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('লাইভ আপডেট রিপোর্ট কপি হয়েছে — চ্যাটে পেস্ট করো!'),
        ),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: const BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topLeft,
            end: Alignment.bottomRight,
            colors: [Color(0xFF070B14), Color(0xFF0D1528), Color(0xFF070E1A)],
          ),
        ),
        child: SafeArea(
          child: Column(
            children: [
              Padding(
                padding: const EdgeInsets.fromLTRB(18, 14, 18, 10),
                child: Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        const Text(
                          'RecoveryPulse',
                          style: TextStyle(
                            fontSize: 22,
                            fontWeight: FontWeight.w800,
                            letterSpacing: 0.4,
                          ),
                        ),
                        Row(
                          children: [
                            Container(
                              width: 8,
                              height: 8,
                              decoration: const BoxDecoration(
                                color: Color(0xFF22E58B),
                                shape: BoxShape.circle,
                              ),
                            ),
                            const SizedBox(width: 6),
                            Text(
                              _connStatus,
                              style: const TextStyle(
                                fontSize: 12,
                                color: Color(0xFF8EA4C8),
                              ),
                            ),
                          ],
                        ),
                      ],
                    ),
                    Row(
                      children: [
                        IconButton.filledTonal(
                          tooltip: 'চ্যাট রিপোর্ট কপি',
                          onPressed: _copyChatReport,
                          icon: const Icon(Icons.copy_all_rounded, size: 20),
                        ),
                        const SizedBox(width: 6),
                        IconButton.filledTonal(
                          tooltip: 'অ্যালার্ম পারমিশন',
                          onPressed: initNotifications,
                          icon: const Icon(
                            Icons.notifications_active_rounded,
                            size: 20,
                          ),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
              Expanded(
                child: _uid == null
                    ? const Center(child: CircularProgressIndicator())
                    : StreamBuilder<QuerySnapshot<Map<String, dynamic>>>(
                        stream: _db
                            .collection('users')
                            .doc(_uid!)
                            .collection('tasks')
                            .snapshots(),
                        builder: (context, snapshot) {
                          final docs = snapshot.data?.docs ?? [];
                          final tasks = docs
                              .map((d) => TaskModel.fromMap(d.data(), d.id))
                              .toList();
                          _latestTasks = tasks;

                          final doneCount =
                              tasks.where((t) => t.status == 'done').length;
                          final timedCount = tasks
                              .where((t) => t.isTimed && t.status != 'done')
                              .length;
                          final progress =
                              tasks.isEmpty ? 0.0 : doneCount / tasks.length;

                          final filtered = tasks.where((t) {
                            if (_filter == 'timed') return t.isTimed;
                            if (_filter == 'pending') return t.status == 'pending';
                            if (_filter == 'done') return t.status == 'done';
                            return true;
                          }).toList();

                          return ListView(
                            padding: const EdgeInsets.symmetric(horizontal: 16),
                            children: [
                              Container(
                                padding: const EdgeInsets.all(18),
                                decoration: BoxDecoration(
                                  borderRadius: BorderRadius.circular(22),
                                  gradient: const LinearGradient(
                                    colors: [
                                      Color(0xFF13223D),
                                      Color(0xFF0E1B31),
                                    ],
                                  ),
                                  border: Border.all(
                                    color: const Color(0xFF22E58B)
                                        .withValues(alpha: 0.28),
                                  ),
                                ),
                                child: Row(
                                  children: [
                                    SizedBox(
                                      width: 68,
                                      height: 68,
                                      child: Stack(
                                        fit: StackFit.expand,
                                        children: [
                                          CircularProgressIndicator(
                                            value: progress,
                                            strokeWidth: 7,
                                            backgroundColor:
                                                const Color(0xFF1E2D4A),
                                            color: const Color(0xFF22E58B),
                                          ),
                                          Center(
                                            child: Text(
                                              '${(progress * 100).round()}%',
                                              style: const TextStyle(
                                                fontWeight: FontWeight.w800,
                                                fontSize: 15,
                                              ),
                                            ),
                                          ),
                                        ],
                                      ),
                                    ),
                                    const SizedBox(width: 16),
                                    Expanded(
                                      child: Column(
                                        crossAxisAlignment:
                                            CrossAxisAlignment.start,
                                        children: [
                                          Text(
                                            '$doneCount / ${tasks.length} টাস্ক কমপ্লিট',
                                            style: const TextStyle(
                                              fontSize: 17,
                                              fontWeight: FontWeight.bold,
                                            ),
                                          ),
                                          const SizedBox(height: 4),
                                          Text(
                                            'Active Alarms: $timedCount • শুধু টাইমড টাস্কে ব্যাকগ্রাউন্ড চালু',
                                            style: const TextStyle(
                                              fontSize: 12,
                                              color: Color(0xFF91A7CE),
                                            ),
                                          ),
                                        ],
                                      ),
                                    ),
                                  ],
                                ),
                              ),
                              const SizedBox(height: 14),
                              SingleChildScrollView(
                                scrollDirection: Axis.horizontal,
                                child: Row(
                                  children: [
                                    _filterChip('all', 'সবগুলো (${tasks.length})'),
                                    _filterChip('timed', '⏰ অ্যালার্ম'),
                                    _filterChip('pending', 'পেন্ডিং'),
                                    _filterChip('done', '✅ ডান'),
                                  ],
                                ),
                              ),
                              const SizedBox(height: 12),
                              if (filtered.isEmpty)
                                Container(
                                  padding: const EdgeInsets.all(24),
                                  decoration: BoxDecoration(
                                    color: const Color(0xFF101829),
                                    borderRadius: BorderRadius.circular(18),
                                    border: Border.all(
                                      color: const Color(0xFF1E2B47),
                                    ),
                                  ),
                                  child: const Text(
                                    'কোনো টাস্ক নেই। নিচের "Import JSON" বাটনে চাপ দিয়ে চ্যাটের টাস্ক বসাও।',
                                    textAlign: TextAlign.center,
                                    style: TextStyle(color: Color(0xFF8EA4C8)),
                                  ),
                                )
                              else
                                ...filtered.map((t) => _taskCard(t)),
                              const SizedBox(height: 90),
                            ],
                          );
                        },
                      ),
              ),
            ],
          ),
        ),
      ),
      floatingActionButton: FloatingActionButton.extended(
        backgroundColor: const Color(0xFF22E58B),
        foregroundColor: const Color(0xFF06130D),
        onPressed: _showImportSheet,
        icon: const Icon(Icons.add_task_rounded),
        label: const Text(
          'Import JSON',
          style: TextStyle(fontWeight: FontWeight.bold),
        ),
      ),
    );
  }

  Widget _filterChip(String id, String label) {
    final active = _filter == id;
    return Padding(
      padding: const EdgeInsets.only(right: 8),
      child: ChoiceChip(
        selected: active,
        label: Text(label),
        selectedColor: const Color(0xFF22E58B).withValues(alpha: 0.22),
        backgroundColor: const Color(0xFF101829),
        labelStyle: TextStyle(
          color: active ? const Color(0xFF22E58B) : const Color(0xFF91A7CE),
          fontWeight: active ? FontWeight.bold : FontWeight.normal,
        ),
        side: BorderSide(
          color: active ? const Color(0xFF22E58B) : const Color(0xFF1F2D4A),
        ),
        onSelected: (_) => setState(() => _filter = id),
      ),
    );
  }

  Widget _taskCard(TaskModel t) {
    final isDone = t.status == 'done';
    final isMissed = t.status == 'missed';
    final accent = isDone
        ? const Color(0xFF22E58B)
        : isMissed
            ? const Color(0xFFFF5C7A)
            : const Color(0xFF38BDF8);

    String alarmLabel = 'Passive (No Background)';
    if (t.isTimed) {
      try {
        final dt = DateTime.parse(t.alarmAt!);
        alarmLabel = '⏰ ${DateFormat('dd MMM, hh:mm a').format(dt)}';
      } catch (_) {
        alarmLabel = '⏰ ${t.alarmAt}';
      }
    }

    return Container(
      margin: const EdgeInsets.only(bottom: 10),
      padding: const EdgeInsets.all(14),
      decoration: BoxDecoration(
        color: const Color(0xFF101829),
        borderRadius: BorderRadius.circular(18),
        border: Border.all(color: accent.withValues(alpha: 0.32)),
      ),
      child: Row(
        children: [
          Container(
            width: 4,
            height: 50,
            decoration: BoxDecoration(
              color: accent,
              borderRadius: BorderRadius.circular(99),
            ),
          ),
          const SizedBox(width: 12),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  t.title,
                  style: TextStyle(
                    fontSize: 15,
                    fontWeight: FontWeight.w700,
                    decoration: isDone ? TextDecoration.lineThrough : null,
                    color: isDone
                        ? const Color(0xFF7B90B5)
                        : const Color(0xFFEAF2FF),
                  ),
                ),
                const SizedBox(height: 4),
                Text(
                  '$alarmLabel • ${t.category}',
                  style: const TextStyle(fontSize: 12, color: Color(0xFF8EA4C8)),
                ),
              ],
            ),
          ),
          IconButton(
            tooltip: 'Done',
            onPressed: () => _updateStatus(t, 'done'),
            icon: Icon(
              Icons.check_circle_rounded,
              color: isDone ? const Color(0xFF22E58B) : const Color(0xFF45597E),
            ),
          ),
          IconButton(
            tooltip: 'Missed',
            onPressed: () => _updateStatus(t, 'missed'),
            icon: Icon(
              Icons.error_outline_rounded,
              color:
                  isMissed ? const Color(0xFFFF5C7A) : const Color(0xFF45597E),
            ),
          ),
        ],
      ),
    );
  }
}

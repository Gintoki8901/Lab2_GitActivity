import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: Scaffold(
        appBar: AppBar(
          title: Text("Laboratory 2 Prototype"),
        ),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                "Simple Application Prototype",
                style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
              ),
              SizedBox(height: 20),
              Text("Name: Jermaine Clyde Inductivo"),
              SizedBox(height: 10),
              Text("Course/Section: BSIT 3.6"),
            ],
          ),
        ),
      ),
    );
  }
}
Laboratory 2 Activity 

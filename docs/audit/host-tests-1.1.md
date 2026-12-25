# OpenSpeech 1.1 - testy na komputerze

25 grudnia 2026 porównałem kod z v1.0.0. Zmieniłem wersję na 1.1 (8), temperaturę na 0,65, skalę długości na 1,0 i obsługę końca wypowiedzi. Zmieniłem też certyfikat podpisujący. Zachowałem identyfikator aplikacji i zestaw zależności.

Sprawdziłem sumy plików z manifestu. Po przywróceniu brakujących źródeł odtworzyłem odcisk zatwierdzonego zestawu z wersji 1.0.

Na Linuksie x86-64 z ONNX Runtime 1.23.2 i biblioteką eSpeak NG z projektu sprawdziłem 17 przypadków fonetycznych, generowanie siedmiu nagrań, tempo, anulowanie i zgodność pięciu krótkich komunikatów z wersjami zakończonymi kropką. Uzyskałem 8/8 w testach narzędzi wydania. Sprawdziłem kompilację debug i release oraz Android Lint. Testy wersji 1.1 na telefonie zostawiam na później.

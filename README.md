<div align="center">

# Flutter Student Registration

**A registration form with field validation, a live preview and a summary screen.**

<img src="https://img.shields.io/badge/Flutter-011356?style=flat-square&logo=flutter&logoColor=16E6FF" alt="Flutter">
<img src="https://img.shields.io/badge/Dart-011356?style=flat-square&logo=dart&logoColor=16E6FF" alt="Dart">
<img src="https://img.shields.io/badge/Material_Design-011356?style=flat-square&logo=materialdesign&logoColor=16E6FF" alt="Material Design">

</div>

## About

I built this app in the mobile development classes of my Systems Analysis and Development degree at USCS, to practice forms and navigation between screens.

## Features

- Form with name, email, age, course and a newsletter option.
- Validation on every required field before saving.
- Preview that updates as you type.
- Summary screen with the submitted data.
- Button to clear the form.

### Validation rules

| Field | Rule |
| --- | --- |
| Name | Required, at least 3 characters |
| Email | Required, in a valid format |
| Age | Required, whole number from 0 to 120 |
| Course | Required, chosen from a list |

## Project structure

```text
lib/
├── main.dart           Form, preview and summary screen
└── model/
    └── Aluno.dart      Student data model
```

The form creates an `Aluno` object and passes it to the summary screen with `Navigator.push`. Nothing is stored after the app closes.

## Getting started

You need [Flutter](https://docs.flutter.dev/get-started/install) installed. Run `flutter doctor` to check your setup.

```bash
git clone https://github.com/mateusprogrid/flutter-student-registration.git
cd flutter-student-registration
flutter pub get
flutter run
```

The interface is in Portuguese.

---

<div align="center">

Built by **Mateus Melo** · [Portfolio](https://hub.mateusmelo.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/mateus-melo-746818364/) · [GitHub](https://github.com/mateusprogrid)

</div>

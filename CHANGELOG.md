# Changelog

## 2026-12-28 — New structure

The exercises follow the lessons of the AI Engineering syllabus: 7 exercises stay, some of them adapted, and 5 are added. The numbers changed. The LearnPack uses Python 3.15, `pytest` 9.2.0 and `pytest-testdox` 3.1.0.

| Exercise | Origin |
| -------- | ------ |
| `001-pet` | `001-understanding-classes` |
| `002-point` | `005-repr-and-eq-methods` |
| `003-text-formatter` | `003-class-with-two-methods` |
| `004-library` | `012-composition`. `count_books()` replaces `__len__` |
| `005-inheritance-and-super` | `006-inheritance-and-super` |
| `006-product-card` | `014-dataclasses` |
| `007-contact-book` | new |
| `008-order-with-lines` | new |
| `009-shopping-cart` | `017-shopping-cart`. `count_units()` replaces `__len__`, and `remove_item()` returns `False` instead of raising an error |
| `010-typed-functions` | new |
| `011-typed-collections` | new |
| `012-the-vet-clinic` | new |

Removed exercises, still available in the Git history: `002-init-and-str-methods`, `004-class-attributes`, `007-polymorphism-with-shapes`, `008-static-methods`, `009-class-methods`, `010-alternative-constructors`, `011-properties-and-encapsulation`, `013-abstract-classes`, `015-generator-method`, `016-custom-iterator`.

## 2026-11-16 — Initial split from master-python-programming-exercises

This LearnPack was created from [master-python-programming-exercises](https://github.com/4GeeksAcademy/master-python-programming-exercises).
Instructions were rewritten (EN/ES), starters now define the function signature, every exercise has
a `test.py` and `solution.hide.py`, and code identifiers and comments are in English.

| New exercise | Origin |
| ------------ | ------ |
| `001-understanding-classes` | `042-understanding_classes` |
| `002-init-and-str-methods` | `042.1-init_and_str_methods` |
| `003-class-with-two-methods` | `024-class-with-two-methods` |
| `004-class-attributes` | new |
| `005-repr-and-eq-methods` | new |
| `006-inheritance-and-super` | `043-inheritance_and_polymorphism` |
| `007-polymorphism-with-shapes` | new |
| `008-static-methods` | `044-static_methods` |
| `009-class-methods` | `045-class_methods` |
| `010-alternative-constructors` | new |
| `011-properties-and-encapsulation` | new |
| `012-composition` | new |
| `013-abstract-classes` | new |
| `014-dataclasses` | new |
| `015-generator-method` | `039-class-that-iterates` |
| `016-custom-iterator` | new |
| `017-shopping-cart` | new |

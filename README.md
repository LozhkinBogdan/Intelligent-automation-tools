# Интеллектуальные инструменты автоматизации

Курс лабораторных работ по работе с большими языковыми моделями (LLM) и мультимодальными системами.

## Описание

Проект содержит 6 лабораторных работ, охватывающих ключевые технологии современного NLP и компьютерного зрения:

| Лабораторная | Тема | Ключевые технологии |
|--------------|------|---------------------|
| **lab-01** | Введение в LLM: работа с готовыми моделями | Hugging Face Transformers, pipeline(), Qwen-2.5 |
| **lab-02** | Тонкая настройка LLM (Fine-tuning) | PEFT, LoRA, QLoRA, bitsandbytes, Dolly-15k |
| **lab-03** | RAG: Retrieval-Augmented Generation | LangChain, FAISS, эмбеддинги, векторный поиск |
| **lab-04** | Векторные базы данных | ChromaDB, семантический поиск, метаданные |
| **lab-05** | Мультимодальные LLM (LMM) | Qwen2.5-VL, Visual Question Answering |
| **lab-06** | Vision-Language Models (VLM) | CLIP, zero-shot классификация изображений |

## Цели курса

- Освоить работу с предобученными языковыми моделями
- Научиться дообучать модели под специфичные задачи
- Построить систему ответов на вопросы по документам (RAG)
- Реализовать мультимодальные приложения (текст + изображения)
- Изучить современные архитектуры VLM и LMM

## Требования

### Минимальные
- Python 3.8+
- 8 GB RAM
- 10 GB свободного места на диске

### Рекомендуемые
- GPU с 6+ GB памяти (NVIDIA T4, RTX 3060+)
- 16 GB RAM
- Доступ к Hugging Face Hub

### Основные зависимости
```
transformers >= 4.48.0
torch >= 2.0
peft
bitsandbytes
langchain
chromadb
faiss-cpu
sentence-transformers
Pillow
```

## Быстрый старт

### 1. Клонирование и установка

```bash
# Перейдите в директорию проекта
cd Intelligent_automation_tools

# Установите базовые зависимости
pip install transformers torch accelerate
```

### 2. Запуск лабораторных

Откройте Jupyter Notebook и запустите соответствующий файл:

```bash
jupyter notebook lab-01.ipynb
```

## 📖 Содержание лабораторных

### Лабораторная 1: Введение в LLM
- Работа с Hugging Face pipeline()
- Генерация текста с разными параметрами
- Классификация тональности
- Question-Answering системы

### Лабораторная 2: Fine-tuning
- Transfer Learning в NLP
- PEFT и LoRA адаптеры
- 4-bit квантование
- Дообучение на датасете инструкций

### Лабораторная 3: RAG
- Борьба с галлюцинациями LLM
- Создание эмбеддингов
- Векторный поиск с FAISS
- Генерация ответов с контекстом

### Лабораторная 4: Векторные базы данных
- ChromaDB для хранения эмбеддингов
- Семантический поиск
- Фильтрация по метаданным
- Гибридный поиск

### Лабораторная 5: Мультимодальные LLM
- Архитектура Qwen2.5-VL
- Visual Question Answering
- Генерация описаний изображений
- Анализ графиков и диаграмм

### Лабораторная 6: Vision-Language Models
- CLIP и контрастивное обучение
- Zero-shot классификация
- Поиск изображений по тексту
- Сравнение моделей (ViT-B/32, ViT-L/14, RN50)

## 📁 Структура проекта

```
Intelligent_automation_tools/
├── README.md
├── lab-01.ipynb    # Введение в LLM
├── lab-02.ipynb    # Fine-tuning
├── lab-03.ipynb    # RAG
├── lab-04.ipynb    # Векторные базы данных
├── lab-05.ipynb    # Мультимодальные LLM
└── lab-06.ipynb    # Vision-Language Models
```

## Полезные ресурсы

- [Hugging Face Documentation](https://huggingface.co/docs)
- [LangChain Documentation](https://python.langchain.com/)
- [Qwen Models](https://huggingface.co/Qwen)
- [CLIP Paper](https://arxiv.org/abs/2103.00020)

## Лицензия

Образовательный проект для изучения технологий NLP и компьютерного зрения.

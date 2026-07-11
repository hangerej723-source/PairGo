<html lang="en">
<голова>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>PairGo - Найти пару</title>
    <style>
        /* ==========================================================
           ВСЕ СТИЛИ ВНУТРИ (внешние файлы не требуются)
           =========================================================== */
        * {
            box-izing: border-box;
        }

        тело {
            фон: #0a0a1a;
            минимальная высота: 100vh;
            отступ: 0;
            отступ: 0;
            font-family: Arial, Helvetica, sans-serif;
            цвет: белый;
        }

        .app-wrapper {
            background-image: url('https://support.cloudinary.com/attachments/token/Hqk3LBz13TTTLhHolewdcfpwK/?name=11ACE250-0A12-4827-813C-3537BB8B39FE.png');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            минимальная высота: 100vh;
            padding: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .app-wrapper::before {
            содержание: '';
            положение: фиксированное;
            верх: 0;
            слева: 0;
            справа: 0;
            дно: 0;
            background: rgba(0, 0, 0, 0.6);
            z-индекс: 0;
        }

        .app-wrapper>* {
            положение: относительное;
            z-индекс: 1;
        }

        /* ===== ЗАСТАВКА ===== */
        #заставка
            положение: фиксированное;
            верх: 0;
            слева: 0;
            ширина: 100%;
            высота: 100%;
            z-индекс: 9999;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            фон: #0a0a1a;
            background-image: url('https://support.cloudinary.com/attachments/token/Hqk3LBz13TTTLhHolewdcfpwK/?name=11ACE250-0A12-4827-813C-3537BB8B39FE.png');
            background-size: cover;
            background-position: center;
            переход: непрозрачность 0,8 с, плавность трансформации 0,8 с;
        }

        #splashScreen.hidden {
            непрозрачность: 0;
            transform: scale(1.05);
            pointer-events: none;
        }

        .splash-overlay {
            положение: абсолютное;
            верх: 0;
            слева: 0;
            ширина: 100%;
            высота: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-индекс: 1;
        }

        .splash-content {
            положение: относительное;
            z-индекс: 2;
            text-align: center;
            padding: 20px;
            ширина: 90%;
            max-width: 500px;
        }

        .splash-title {
            font-size: 4.5rem;
            font-weight: 900;
            background: linear-gradient(135deg, #fbbf24, #f59e0b, #f97316);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            межбуквенный интервал: 4px;
            margin-bottom: 8px;
            анимация: pulseGlow 2s ease-in-out infinite;
        }

        @keyframes pulseGlow {
            0%,
            100% {
                text-shadow: 0 0 40px rgba(251, 191, 36, 0.3);
            }
            50% {
                text-shadow: 0 0 60px rgba(251, 191, 36, 0.6), 0 0 80px rgba(251, 191, 36, 0.2);
            }
        }

        .splash-subtitle {
            font-size: 1.2rem;
            color: rgba(255, 255, 255, 0.8);
            межбуквенный интервал: 6 пикселей;
            font-weight: 300;
            margin-bottom: 40px;
        }

        .progress-container {
            ширина: 100%;
            max-width: 400px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.15);
            border-radius: 50px;
            padding: 4px;
            backdrop-filter: blur(4px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
        }

        .progress-bar {
            высота: 10 пикселей;
            border-radius: 50px;
            background: linear-gradient(90deg, #fbbf24, #f59e0b, #f97316);
            ширина: 0%;
            Переход: ширина 0,1 с, линейный;
            box-shadow: 0 0 20px rgba(251, 191, 36, 0.3);
        }

        .progress-text {
            color: rgba(255, 255, 255, 0.9);
            font-size: 0.9rem;
            margin-top: 12px;
            межбуквенный интервал: 2px;
            font-weight: 300;
        }

        .loader {
            ширина: 40 пикселей;
            высота: 40 пикселей;
            border: 3px solid rgba(255, 255, 255, 0.1);
            border-top: 3px solid #fbbf24;
            радиус границы: 50%;
            анимация: вращение 0,8 с, линейное, бесконечное;
            margin: 20px auto 0;
        }

        @keyframes spin {
            0% {
                transform: rotate(0deg);
            }
            100% {
                transform: rotate(360deg);
            }
        }

        /* ===== ИГРОВОЙ СТОЛ ===== */
        .game-table {
            background: linear-gradient(145deg, #1a6b3c, #0f4a2a);
            border-radius: 30px;
            box-shadow: inset 0 0 30px rgba(0, 0, 0, 0.6), 0 10px 40px rgba(0, 0, 0, 0.5);
            padding: 20px;
            минимальная высота: 400 пикселей;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
            зазор: 8 пикселей;
        }

        /* ===== КАРТЫ ===== */
        .card {
            перспектива: 800 пикселей;
            курсор: указатель;
            transition: transform 0.3s, box-shadow 0.3s;
            flex-shrink: 0;
            border-radius: 14px;
            ширина: 80 пикселей;
            высота: 110 пикселей;
        }

        .card:hover:not(.matched):not(.disabled):not(.flipped) {
            transform: translateY(-10px) scale(1.03);
            z-индекс: 10;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
        }

        .card-inner {
            положение: относительное;
            ширина: 100%;
            высота: 100%;
            переход: преобразование 0,6 с;
            transform-style: preserve-3d;
            border-radius: 14px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .card.flipped .card-inner {
            transform: rotateY(180deg);
        }

        .card.matched .card-inner {
            transform: rotateY(180deg) scale(0.92);
        }

        .card.matched {
            Прозрачность: 0,6;
            курсор: по умолчанию;
            фильтр: оттенки серого (0.3);
        }

        .card-front,
        .card-back {
            положение: абсолютное;
            ширина: 100%;
            высота: 100%;
            backface-visibility: hidden;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            user-select: none;
            font-size: 2.5rem;
        }

        .card-back {
            background: linear-gradient(145deg, #2b7be0, #1a4f9e);
            border: 3px solid #4a9eff;
            transform: rotateY(0deg);
        }

        .card-back::after {
            содержание: "?";
            color: rgba(255, 255, 255, 0.4);
            font-size: 3rem;
            font-weight: 900;
        }

        .card-front {
            фон: белый;
            transform: rotateY(180deg);
            border: 3px solid #f0c27a;
            font-size: 2.8rem;
        }

        /* ===== КНОПКИ УРОВНЯ ===== */
        .level-btn {
            переход: все 0,2 с;
            border-radius: 12px;
            padding: 10px 16px;
            отступ: 4px;
            border: 2px solid #4a9eff;
            фон: #1e293b;
            цвет: белый;
            font-weight: bold;
            курсор: указатель;
            min-width: 70px;
            font-size: 0.8rem;
        }

        .level-btn.active {
            фон: #4a9eff;
            border-color: #f0c27a;
            transform: scale(1.05);
            box-shadow: 0 0 20px #4a9eff88;
        }

        .level-btn.locked {
            непрозрачность: 0,4;
            курсор: недопустимо;
            фильтр: оттенки серого (0.8);
        }

        .level-btn:not(.locked):hover {
            фон: #2d3b4f;
            transform: scale(1.02);
        }

        .level-btn.completed {
            border-color: #4ade80;
            фон: #1a3a2a;
        }

        /* ===== ВЕСТИБЮЛЬ ===== */
        .lobby-card {
            background: rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(10px);
            border-radius: 30px;
            border: 1px solid rgba(255, 255, 255, 0.15);
            padding: 30px;
            ширина: 100%;
            max-width: 900px;
            margin: 0 auto;
        }

        .settings-btn {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid rgba(255, 255, 255, 0.2);
            радиус границы: 50%;
            ширина: 44 пикселя;
            высота: 44 пикселя;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            переход: все 0,3 с;
            курсор: указатель;
            цвет: белый;
        }

        .settings-btn:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: rotate(60deg);
        }

        /* ===== МАГАЗИН ===== */
        .shop-item {
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 15px;
            переход: все 0,3 с;
            курсор: указатель;
        }

        .shop-item:hover {
            transform: translateY(-5px);
            border-color: #4a9eff;
            background: rgba(255, 255, 255, 0.1);
        }

        .shop-item.owned {
            border-color: #4ade80;
            background: rgba(74, 222, 128, 0.1);
        }

        .shop-item.active {
            border-color: #fbbf24;
            box-shadow: 0 0 30px rgba(251, 191, 36, 0.2);
        }

        .shop-item .preview-emoji {
            font-size: 2.5em;
            display: inline-block;
            margin: 0 2px;
        }

        .shop-item .preview-flag {
            font-size: 3.2em;
            display: inline-block;
            margin: 0 2px;
        }

        /* ===== СТРАНИЧНАЯ ПАНЕЛЬ ===== */
        .pagination-btn {
            background: rgba(251, 191, 36, 0.15);
            border: 2px solid #fbbf24;
            радиус границы: 50%;
            ширина: 44 пикселя;
            высота: 44 пикселя;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            переход: все 0,3 с;
            курсор: указатель;
            цвет: #fbbf24;
        }

        .pagination-btn:hover:not(:disabled) {
            background: rgba(251, 191, 36, 0.3);
            transform: scale(1.1);
            box-shadow: 0 0 20px rgba(251, 191, 36, 0.2);
        }

        .pagination-btn:disabled {
            непрозрачность: 0,3;
            курсор: недопустимо;
            border-color: rgba(255, 255, 255, 0.2);
            color: rgba(255, 255, 255, 0.2);
        }

        .page-indicator {
            цвет: #fbbf24;
            font-size: 14px;
            min-width: 60px;
            text-align: center;
            font-weight: 600;
            межбуквенный интервал: 0,5px;
        }

        /* ===== МОДАЛЬНОЕ ОПЕРАЦИЯ ===== */
        .modal-overlay {
            положение: фиксированное;
            верх: 0;
            слева: 0;
            ширина: 100%;
            высота: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-индекс: 10000;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .modal-overlay.active {
            display: flex;
        }

        .modal-content {
            фон: #1e293b;
            border-radius: 30px;
            padding: 30px;
            max-width: 600px;
            ширина: 100%;
            border: 2px solid rgba(251, 191, 36, 0.3);
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
            максимальная высота: 85vh;
            overflow-y: auto;
        }

        .modal-content h2 {
            цвет: #fbbf24;
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 20px;
            text-align: center;
        }

        .modal-content .modal-close {
            background: rgba(255, 255, 255, 0.1);
            граница: отсутствует;
            цвет: белый;
            padding: 8px 16px;
            радиус границы: 50%;
            font-size: 20px;
            курсор: указатель;
            переход: все 0,3 с;
            ширина: 40 пикселей;
            высота: 40 пикселей;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .modal-content .modal-close:hover {
            background: rgba(255, 255, 255, 0.2);
        }

        .modal-content .policy-btn {
            display: block;
            ширина: 100%;
            padding: 15px;
            margin: 10px 0;
            background: rgba(251, 191, 36, 0.15);
            border: 2px solid rgba(251, 191, 36, 0.3);
            border-radius: 16px;
            цвет: белый;
            font-size: 1.1rem;
            font-weight: 600;
            курсор: указатель;
            переход: все 0,3 с;
            text-align: center;
        }

        .modal-content .policy-btn:hover {
            background: rgba(251, 191, 36, 0.25);
            transform: scale(1.02);
        }

        .policy-text {
            color: rgba(255, 255, 255, 0.85);
            font-size: 0.85rem;
            межстрочный интервал: 1.6;
            padding: 15px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 12px;
            white-space: pre-wrap;
            max-height: 400px;
            overflow-y: auto;
            border-left: 3px solid #fbbf24;
        }

        .policy-close-btn {
            display: block;
            ширина: 100%;
            padding: 12px;
            margin-top: 10px;
            background: rgba(251, 191, 36, 0.2);
            border: 2px solid #fbbf24;
            border-radius: 12px;
            цвет: #fbbf24;
            font-size: 1rem;
            font-weight: 600;
            курсор: указатель;
            переход: все 0,3 с;
            text-align: center;
        }

        .policy-close-btn:hover {
            background: rgba(251, 191, 36, 0.3);
            transform: scale(1.02);
        }

        .version-text {
            text-align: center;
            color: rgba(255, 255, 255, 0.3);
            font-size: 0.7rem;
            margin-top: 20px;
            межбуквенный интервал: 1 пиксель;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            padding-top: 15px;
        }

        /* ===== КНОПКА ПОДСКАЗКИ ===== */
        .hint-btn {
            background: rgba(251, 191, 36, 0.2);
            border: 2px solid #fbbf24;
            border-radius: 14px;
            padding: 8px 16px;
            цвет: #fbbf24;
            font-weight: bold;
            font-size: 0.9rem;
            курсор: указатель;
            переход: все 0,3 с;
            display: flex;
            align-items: center;
            зазор: 6 пикселей;
        }

        .hint-btn:hover:not(:disabled) {
            background: rgba(251, 191, 36, 0.35);
            transform: scale(1.05);
        }

        .hint-btn:disabled {
            непрозрачность: 0,4;
            курсор: недопустимо;
            преобразование: нет;
        }

        /* ===== ЕЖЕДНЕВНЫЙ БОНУС ===== */
        .daily-banner {
            background: rgba(251, 191, 36, 0.15);
            border: 2px solid rgba(251, 191, 36, 0.3);
            border-radius: 16px;
            padding: 12px 18px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            зазор: 10 пикселей;
            margin-bottom: 15px;
        }

        .daily-banner .day-text {
            цвет: #fbbf24;
            font-weight: bold;
            font-size: 1rem;
        }

        .daily-banner .reward-text {
            цвет: белый;
            font-size: 0.95rem;
        }

        .daily-banner .claim-btn {
            фон: #fbbf24;
            цвет: #1a1a2e;
            граница: отсутствует;
            padding: 6px 18px;
            border-radius: 10px;
            font-weight: bold;
            курсор: указатель;
            переход: все 0,3 с;
        }

        .daily-banner .claim-btn:hover {
            transform: scale(1.05);
            фон: #fcd34d;
        }

        .daily-banner .claimed-text {
            цвет: #4ade80;
            font-weight: bold;
        }

        /* ===== Таймер ===== */
        .timer-warning {
            цвет: #f87171;
            анимация: моргание 0,5 с плавное бесконечное чередование;
        }

        @keyframes blink {
            от {
                непрозрачность: 1;
            }
            к {
                непрозрачность: 0,3;
            }
        }

        /* ===== КОНФЕТТИ ===== */
        @keyframes confettiFall {
            0% {
                transform: translateY(0) rotate(0deg);
                непрозрачность: 1;
            }
            100% {
                transform: translateY(105vh) rotate(720deg);
                непрозрачность: 0;
            }
        }

        .скрытый {
            display: none !important;
        }

        .flex {
            display: flex;
        }
        .flex-wrap {
            flex-wrap: wrap;
        }
        .items-center {
            align-items: center;
        }
        .justify-between {
            justify-content: space-between;
        }
        .justify-center {
            justify-content: center;
        }
        .justify-end {
            justify-content: flex-end;
        }
        .gap-2 {
            зазор: 8 пикселей;
        }
        .gap-3 {
            зазор: 12 пикселей;
        }
        .gap-4 {
            зазор: 16 пикселей;
        }
        .gap-6 {
            зазор: 24 пикселя;
        }
        .mb-4 {
            margin-bottom: 16px;
        }
        .mb-6 {
            margin-bottom: 24px;
        }
        .mb-8 {
            margin-bottom: 32px;
        }
        .mt-2 {
            margin-top: 8px;
        }
        .mt-4 {
            margin-top: 16px;
        }
        .mt-6 {
            margin-top: 24px;
        }
        .text-center {
            text-align: center;
        }
        .text-2xl {
            font-size: 1.5rem;
        }
        .text-3xl {
            font-size: 1.875rem;
        }
        .text-5xl {
            font-size: 3rem;
        }
        .text-sm {
            font-size: 0.875rem;
        }
        .text-lg {
            font-size: 1.125rem;
        }
        .text-xl {
            font-size: 1.25rem;
        }
        .font-bold {
            font-weight: 700;
        }
        .font-extrabold {
            font-weight: 800;
        }
        .text-gray-300 {
            цвет: #d1d5db;
        }
        .text-gray-400 {
            цвет: #9ca3af;
        }
        .text-yellow-300 {
            цвет: #fcd34d;
        }
        .text-yellow-400 {
            цвет: #fbbf24;
        }
        .text-green-400 {
            цвет: #4ade80;
        }
        .text-white {
            цвет: белый;
        }
        .bg-gradient-to-r {
            background-image: linear-gradient(to right, #fcd34d, #fb923c, #f87171);
        }
        .bg-clip-text {
            -webkit-background-clip: text;
            background-clip: text;
        }
        .bg-white\/10 {
            background: rgba(255, 255, 255, 0.1);
        }
        .bg-blue-600 {
            фон: #2563eb;
        }
        .bg-blue-600:hover {
            фон: #1d4ed8;
        }
        .bg-purple-600 {
            фон: #7c3aed;
        }
        .bg-purple-600:hover {
            фон: #6d28d9;
        }
        .bg-gray-700 {
            фон: #374151;
        }
        .bg-gray-700:hover {
            фон: #4b5563;
        }
        .bg-red-600\/70 {
            background: rgba(220, 38, 38, 0.7);
        }
        .bg-red-600\/70:hover {
            background: rgba(220, 38, 38, 1);
        }
        .bg-green-700\/80 {
            background: rgba(21, 128, 61, 0.8);
        }
        .bg-red-700\/80 {
            background: rgba(185, 28, 28, 0.8);
        }
        .bg-yellow-500 {
            фон: #eab308;
        }
        .bg-yellow-500:hover {
            фон: #ca8a04;
        }
        .bg-yellow-500\/20 {
            background: rgba(234, 179, 8, 0.2);
        }
        .rounded-2xl {
            border-radius: 16px;
        }
        .rounded-full {
            border-radius: 9999px;
        }
        .rounded-xl {
            border-radius: 12px;
        }
        .p-4 {
            padding: 16px;
        }
        .p-6 {
            padding: 24px;
        }
        .px-4 {
            padding-left: 16px;
            padding-right: 16px;
        }
        .px-5 {
            padding-left: 20px;
            padding-right: 20px;
        }
        .px-8 {
            padding-left: 32px;
            padding-right: 32px;
        }
        .px-10 {
            padding-left: 40px;
            padding-right: 40px;
        }
        .py-2 {
            padding-top: 8px;
            padding-bottom: 8px;
        }
        .py-3 {
            padding-top: 12px;
            padding-bottom: 12px;
        }
        .py-4 {
            padding-top: 16px;
            padding-bottom: 16px;
        }
        .shadow-lg {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }
        .переход {
            переход: все 0,3 с;
        }
        .hover\:scale-105:hover {
            transform: scale(1.05);
        }
        .min-w-\[120px\] {
            min-width: 120px;
        }
        .w-full {
            ширина: 100%;
        }
        .max-w-6xl {
            max-width: 72rem;
        }
        .mx-auto {
            margin-left: auto;
            margin-right: auto;
        }
        .сетка {
            display: grid;
        }
        .grid-cols-2 {
            grid-template-columns: repeat(2, 1fr);
        }
        .grid-cols-1 {
            grid-template-columns: repeat(1, 1fr);
        }
        .gap-3 {
            зазор: 12 пикселей;
        }
        .gap-4 {
            зазор: 16 пикселей;
        }

        @media (min-width: 640px) {
            .sm\:grid-cols-2 {
                grid-template-columns: repeat(2, 1fr);
            }
            .sm\:grid-cols-4 {
                grid-template-columns: repeat(4, 1fr);
            }
            .sm\:grid-cols-5 {
                grid-template-columns: repeat(5, 1fr);
            }
        }

        @media (min-width: 1024px) {
            .lg\:grid-cols-4 {
                grid-template-columns: repeat(4, 1fr);
            }
        }

        @media (max-width: 640px) {
            .splash-title {
                font-size: 3rem;
            }
            .splash-subtitle {
                font-size: 1rem;
                межбуквенный интервал: 4px;
            }
            .lobby-card {
                padding: 15px;
            }
            .modal-content {
                padding: 20px;
                отступ: 10px;
                максимальная высота: 90vh;
            }
            .daily-banner {
                flex-direction: column;
                text-align: center;
            }
            .hint-btn {
                font-size: 0.75rem;
                padding: 6px 12px;
            }
            .card {
                ширина: 60 ​​пикселей;
                высота: 85 пикселей;
            }
            .card-front {
                font-size: 2rem;
            }
            .card-back::after {
                font-size: 2rem;
            }
            .text-5xl {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<тело>

    <!-- ===== ЗАСТАВКА ===== -->
    <div id="splashScreen">
        <div class="splash-overlay"></div>
        <div class="splash-content">
            <div class="splash-title">PAIRGO</div>
            <div class="splash-subtitle" id="splashSubtitle">НАЙДИТЕ ПАРУ</div>
            <div class="progress-container">
                <div class="progress-bar" id="progressBar"></div>
            </div>
            <div class="progress-text" id="progressText">0%</div>
            <div class="loader"></div>
        </div>
    </div>

    <!-- ===== ОСНОВНОЕ ПРИЛОЖЕНИЕ ===== -->
    <div class="app-wrapper">
        <div id="app" class="w-full max-w-6xl mx-auto" style="display:none;">

            <!-- ===== ВЕСТИБЮЛЬ ===== -->
            <div id="lobbyScreen" class="lobby-card">
                <div class="flex justify-end mb-4">
                    <button class="settings-btn" id="settingsBtn">вљ™пёЏ</button>
                </div>

                <div class="text-center mb-8">
                    <h1 class="text-5xl font-extrabold bg-gradient-to-r bg-clip-text text-transparent" style="color: transparent; background-image: linear-gradient(to right, #fcd34d, #fb923c, #f87171);">
                        рџЋЇ <span id="lobbyTitle">Найдите пару</span>
                    </h1>
                    <p class="text-gray-300 text-lg mt-2" id="lobbySubtitle">Тренируйте свою память и зарабатывайте монеты!</p>
                </div>

                <div id="dailyBanner" class="daily-banner"></div>

                <div class="flex flex-wrap justify-center gap-6 mb-8">
                    <div class="bg-white/10 rounded-2xl p-4 text-center min-w-[120px]">
                        <div class="text-3xl">рџЏ†</div>
                        <div class="text-sm text-gray-300" id="levelsLabel">Уровни</div>
                        <div class="text-2xl font-bold text-yellow-300" id="totalLevels">150</div>
                    </div>
                    <div class="bg-white/10 rounded-2xl p-4 text-center min-w-[120px]">
                        <div class="text-3xl">вђ</div>
                        <div class="text-sm text-gray-300" id="unlockedLabel">Разблокировано</div>
                        <div class="text-2xl font-bold text-green-400" id="unlockedCount">1</div>
                    </div>
                    <div class="bg-white/10 rounded-2xl p-4 text-center min-w-[120px]">
                        <div class="text-3xl">рџЄ™</div>
                        <div class="text-sm text-gray-300" id="coinsLabel">Монеты</div>
                        <div class="text-2xl font-bold text-yellow-400" id="coinDisplay">0</div>
                    </div>
                </div>

                <div class="flex flex-wrap justify-center gap-4">
                    <button id="goToTablesBtn" class="bg-blue-600 text-white text-xl px-10 py-4 rounded-full font-bold shadow-lg transition hover:scale-105 flex items-center gap-3">
                        <span>рџѓЏ</span> <span id="toTablesBtn">To Tables</span>
                    </button>
                    <button id="goToShopBtn" class="bg-purple-600 text-white text-xl px-10 py-4 rounded-full font-bold shadow-lg transition hover:scale-105 flex items-center gap-3">
                        <span>рџ›'</span> <span id="shopBtn">Магазин</span>
                    </button>
                </div>
            </div>

            <!-- ===== ВЫБОР УРОВНЯ ===== -->
            <div id="levelSelectScreen" class="hidden lobby-card">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-3xl font-bold text-white">рџ“љ <span id="levelsTitle">Уровни</span></h2>
                    <div class="flex items-center gap-4">
                        <span class="bg-yellow-500/20 px-4 py-2 rounded-full text-yellow-400 font-bold">
                            рџЄ™ <span id="coinDisplayLevels">0</span>
                        </span>
                        <button id="backToLobbyBtn" class="bg-gray-700 text-white px-5 py-2 rounded-full text-sm font-semibold transition hover:bg-gray-600">
                            в†ђ <span id="backBtn">Назад</span>
                        </button>
                    </div>
                </div>

                <div class="flex items-center justify-center gap-4 mb-6">
                    <button class="pagination-btn" id="prevPageBtn">в—Ђ</button>
                    <span class="page-indicator" id="pageIndicator">Страница 1 / 15</span>
                    <button class="pagination-btn" id="nextPageBtn">в–¶</button>
                </div>

                <div id="levelGrid" class="grid grid-cols-2 sm:grid-cols-5 gap-3"></div>
            </div>

            <!-- ===== МАГАЗИН ===== -->
            <div id="shopScreen" class="hidden lobby-card">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-3xl font-bold text-white">рџ›' <span id="shopTitle">Магазин скинов</span></h2>
                    <div class="flex items-center gap-4">
                        <span class="bg-yellow-500/20 px-4 py-2 rounded-full text-yellow-400 font-bold">
                            рџЄ™ <span id="coinDisplayShop">0</span>
                        </span>
                        <button id="backToLobbyFromShopBtn" class="bg-gray-700 text-white px-5 py-2 rounded-full text-sm font-semibold transition hover:bg-gray-600">
                            в†ђ <span id="backBtnShop">Назад</span>
                        </button>
                    </div>
                </div>
                <div id="shopGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>

            <!-- ===== Игровой экран ===== -->
            <div id="gameScreen" class="hidden">
                <div class="flex justify-between items-center mb-4 flex-wrap gap-2">
                    <button id="backToLevelsBtn" class="bg-gray-700 text-white px-4 py-2 rounded-full text-sm font-semibold transition hover:bg-gray-600">
                        в†ђ <span id="gameBackBtn">Уровни</span>
                    </button>
                    <div class="flex items-center gap-4 flex-wrap">
                        <span class="bg-white/10 px-4 py-2 rounded-full text-sm text-white">
                            рџЋЇ <span id="gameLevelLabel">Level</span> <span id="currentLevelDisplay">1</span>
                        </span>
                        <span class="bg-white/10 px-4 py-2 rounded-full text-sm text-white">
                            рџ•' <span id="gameMovesLabel">Движения</span>: <span id="movesDisplay">0</span>
                        </span>
                        <span class="bg-white/10 px-4 py-2 rounded-full text-sm" id="timerContainer">
                            вЏ±пёЏ <span id="timerDisplay">0</span>s / <span id="timeLimitDisplay">0</span>s
                        </span>
                        <span class="bg-yellow-500/20 px-4 py-2 rounded-full text-sm text-yellow-400">
                            рџЄ™ <span id="coinDisplayGame">0</span>
                        </span>
                    </div>
                    <div class="flex gap-2">
                        <button id="hintBtn" class="hint-btn" disabled>рџ'Ў <span id="hintText">Подсказка (20)</span></button>
                        <button id="resetGameBtn" class="bg-red-600/70 hover:bg-red-600 text-white px-4 py-2 rounded-full text-sm font-semibold transition">
                            рџ”„
                        </button>
                    </div>
                </div>

                <div class="game-table" id="gameTable"></div>

                <div id="winMessage" class="hidden text-center mt-6 p-6 bg-green-700/80 rounded-2xl backdrop-blur-sm border-2 border-green-300">
                    <div class="text-4xl font-bold text-yellow-300" id="winTitle">рџЋ‰ Победа!</div>
                    <div class="text-lg mt-2 text-white" id="winText">Вы нашли все пары за <span id="winMoves">0</span> ходов и <span id="winTime">0</span> секунд!</div>
                    <div class="text-lg text-yellow-300 font-bold mt-1">+<span id="winCoins">0</span> рџЄ™ <span id="winCoinsLabel">coins</span></div>
                    <button id="nextLevelBtn" class="mt-4 bg-yellow-500 hover:bg-yellow-400 text-gray-900 px-8 py-3 rounded-full font-bold text-lg transition hover:scale-105">
                        вћЎпёЏ <span id="nextLevelBtnText">Следующий уровень</span>
                    </button>
                </div>

                <div id="timeoutMessage" class="hidden text-center mt-6 p-6 bg-red-700/80 rounded-2xl backdrop-blur-sm border-2 border-red-300">
                    <div class="text-4xl font-bold text-red-200" id="timeoutTitle">вЏ° Время вышло!</div>
                    <div class="text-lg mt-2 text-white" id="timeoutText">Попробуйте еще раз, у вас получится!</div>
                    <button id="retryTimeoutBtn" class="mt-4 bg-yellow-500 hover:bg-yellow-400 text-gray-900 px-8 py-3 rounded-full font-bold text-lg transition hover:scale-105">
                        рџ”„ <span id="retryBtnText">Попробуйте еще раз</span>
                    </button>
                </div>
            </div>

        </div>
    </div>

    <!-- ===== МОДАЛЬНОЕ ОКНО НАСТРОЕК ===== -->
    <div class="modal-overlay" id="settingsModal">
        <div class="modal-content">
            <div class="flex justify-between items-center mb-4">
                <h2>вљ™пёЏ <span id="settingsTitle">Настройки</span></h2>
                <button class="modal-close" id="closeSettingsBtn">вњ•</button>
            </div>

            <!-- Переключить язык -->
            <button id="langToggleBtn" class="policy-btn" style="background: rgba(251,191,36,0.25); border-color: #fbbf24;">
                рџЊђ <span id="langToggleText">Русский / английский</span>
            </button>

            <button class="policy-btn" id="privacyPolicyBtn">рџ”' <span id="privacyBtnText">Политика конфиденциальности</span></button>
            <div id="privacyPolicyWrapper" class="hidden">
                <div id="privacyPolicyText" class="policy-text">
                    Политика конфиденциальности PAIRGO...</span>
                </div>
                <button class="policy-close-btn" id="closePrivacyBtn">вњ• <span id="closeBtnText">Закрыть</span></button>
            </div>

            <button class="policy-btn" id="termsBtn">рџ“њ <span id="termsBtnText">Условия использования</span></button>
            <div id="termsWrapper" class="hidden">
                <div id="termsText" class="policy-text">
                    Условия использования PAIRGO...</span>
                </div>
                <button class="policy-close-btn" id="closeTermsBtn">вњ• <span id="closeTermsBtnText">Закрыть</span></button>
            </div>

            <div class="version-text"><span id="versionLabel">Версия</span> 1.2.0</div>
        </div>
    </div>

    <script>
        // ============================================================
        // PAIRGO — Полная игровая логика + перевод с английского на русский и наоборот
        // ============================================================

        // ---------- ПЕРЕВОДЫ ----------
        const LANG = {
            эн: {
                splashSubtitle: 'НАЙДИ ПАРУ',
                lobbyTitle: 'Найди пару',
                lobbySubtitle: 'Тренируйте свою память и зарабатывайте монеты!',
                levelsLabel: 'Levels',
                unlockedLabel: 'Разблокировано',
                coinsLabel: 'Монеты',
                toTablesBtn: 'К таблицам',
                shopBtn: 'Магазин',
                levelsTitle: 'Levels',
                backBtn: 'Назад',
                pageLabel: 'Страница',
                shopTitle: 'Skin Shop',
                backBtnShop: 'Назад',
                gameLevelLabel: 'Уровень',
                gameMovesLabel: 'Действия',
                hintText: 'Подсказка (20)',
                hintUsed: 'Used',
                hintNeed: 'Нужно 20 монет',
                gameBackBtn: 'Уровни',
                winTitle: 'рџЋ‰ Победа!',
                winText: 'Вы нашли все пары за {ходов} ходов и {время} секунд!',
                winCoinsLabel: 'coins',
                nextLevelBtnText: 'Следующий уровень',
                timeoutTitle: 'ВВремя вышло!',
                timeoutText: 'Попробуй ещё раз, у тебя получится!',
                retryBtnText: 'Попробуйте еще раз',
                dailyDay: 'Day',
                dailyClaimed: 'Заявлено',
                dailyTomorrow: 'Завтра',
                dailyReward: 'Награда',
                dailyClaim: 'Claim',
                settingsTitle: 'Настройки',
                langToggle: 'Русский / Английский',
                privacyBtnText: 'Политика конфиденциальности',
                termsBtnText: 'Условия использования',
                closeBtnText: 'Закрыть',
                closeTermsBtnText: 'Закрыть',
                versionLabel: 'Version',
                privacyText: 'Политика конфиденциальности PAIRGO...',
                termsTextContent: 'Условия использования PAIRGO...',
                coinsShort: 'coins',
                movesShort: 'moves',
                secondsShort: 'sec'
            },
            ру: {
                всплескСубтитр: 'АВР™В'А',
                лоббиТитул: 'РќР°Р№РїР°СЂСѓ',
                лоббиСубтитр: 'РўСЂРµРЅРёСЂСѓР№ РїР°РјСЏС‚СЊ Рё Н°СЂР°Р°С‚С‹РІР°Р№ РјРѕРЅРµС‚С‹!',
                levelLabel: 'РЈСЂРѕРІРЅРµР№',
                разблокированоЯрлык: 'РћС‚РєСЂС‹С‚Рѕ',
                монетыЭтикетка: 'РњРѕРЅРµС‚С‹',
                toTablesBtn: 'Нет',
                shopBtn: 'РњР°Р°Р·РёРЅ',
                уровниНазвание: 'РЈСЂРѕРІРЅРё',
                backBtn: 'Нет',
                pageLabel: 'Строй',
                shopTitle: 'РњР°Р°Р·РЁРЅ СЃРєРЁРЅРѕРІ',
                backBtnShop: 'Нет',
                gameLevelLabel: 'НЕТ',
                gameMovesLabel: 'Нет',
                подсказкаText: 'Нет (20)',
                подсказкаИспользуется: 'Р˜СЃРїРѕР»СЊР·РѕРІР°РЅР°',
                подсказкаНужно: 'Создать 20 мк',
                gameBackBtn: 'Нет',
                winTitle: 'рџЋ‰ РџРѕР±ХХР°!',
                winText: 'Н'С‹ НЅР°С€Р»РІСЃРµ РїР°СЂС‹ Н·Р° {перемещается} С…РѕРґРѕРІ Нё {время} СЃРµРєСѓРЅРґ!',
                winCoinsLabel: 'Нет',
                nextLevelBtnText: 'Сервис',
                timeoutTitle: 'вЏ° Нынче!',
                timeoutText: 'Нет, Сѓ РІР°СЃ РїРѕР»СѓС‡РёС‚СЃСЏ!',
                retryBtnText: 'Добавлено',
                dailyDay: 'Н',
                dailyЗаявлено: 'РџРѕР»СѓС‡РµРЅРѕ',
                dailyTomorrow: 'Нет',
                dailyReward: 'РќР°РіСЂР°ХР°',
                dailyClaim: 'Нет',
                SettingsTitle: 'РќР°СЃС‚СЂРѕР№РєРё',
                langToggle: 'Русский / Английский',
                PrivacyBtnText: 'Персонаж',
                termBtnText: 'РЈСЃР»РѕРІРёСЏ РёСЃРїРѕР»СЊР·РѕРІР°РЅРёСЏ',
                closeBtnText: 'Нет',
                closeTermsBtnText: 'Р°РєСЂС‹С‚СЊ',
                Метка версии: 'Нет',
                PrivacyText: 'Нет доступа PAIRGO...',
                termsTextContent: 'Добавлена ​​информация PAIRGO...',
                coinShort: 'РјРѕРЅРµС',
                movingShort: 'С…РѕРґРѕРІ',
                секундыShort: 'СЃРµРєСѓРЅРґ'
            }
        };

        let currentLang = 'en';

        функция t(key) {
            const keys = key.split('.');
            let value = LANG[currentLang];
            for (const k of keys) {
                if (value && value[k] !== undefined) {
                    значение = значение[k];
                } еще {
                    клавиша возврата;
                }
            }
            возвращаемое значение;
        }

        функция updateAllTexts() {
            document.getElementById('splashSubtitle').textContent = t('splashSubtitle');
            document.getElementById('lobbyTitle').textContent = t('lobbyTitle');
            document.getElementById('lobbySubtitle').textContent = t('lobbySubtitle');
            document.getElementById('levelsLabel').textContent = t('levelsLabel');
            document.getElementById('unlockedLabel').textContent = t('unlockedLabel');
            document.getElementById('coinsLabel').textContent = t('coinsLabel');
            document.getElementById('toTablesBtn').textContent = t('toTablesBtn');
            document.getElementById('shopBtn').textContent = t('shopBtn');
            document.getElementById('levelsTitle').textContent = t('levelsTitle');
            document.getElementById('backBtn').textContent = t('backBtn');
            document.getElementById('shopTitle').textContent = t('shopTitle');
            document.getElementById('backBtnShop').textContent = t('backBtnShop');
            document.getElementById('gameBackBtn').textContent = t('gameBackBtn');
            document.getElementById('gameLevelLabel').textContent = t('gameLevelLabel');
            document.getElementById('gameMovesLabel').textContent = t('gameMovesLabel');
            document.getElementById('winTitle').textContent = t('winTitle');
            document.getElementById('winCoinsLabel').textContent = t('winCoinsLabel');
            document.getElementById('nextLevelBtnText').textContent = t('nextLevelBtnText');
            document.getElementById('timeoutTitle').textContent = t('timeoutTitle');
            document.getElementById('timeoutText').textContent = t('timeoutText');
            document.getElementById('retryBtnText').textContent = t('retryBtnText');
            document.getElementById('settingsTitle').textContent = t('settingsTitle');
            document.getElementById('langToggleText').textContent = t('langToggle');
            document.getElementById('privacyBtnText').textContent = t('privacyBtnText');
            document.getElementById('termsBtnText').textContent = t('termsBtnText');
            document.getElementById('closeBtnText').textContent = t('closeBtnText');
            document.getElementById('closeTermsBtnText').textContent = t('closeTermsBtnText');
            document.getElementById('versionLabel').textContent = t('versionLabel');
            document.getElementById('privacyText').textContent = t('privacyText');
            document.getElementById('termsTextContent').textContent = t('termsTextContent');
            updateHintButtonText();
            updateDailyBanner();
            updateWinText();
            updatePageIndicator();
        }

        function updateHintButtonText() {
            const hintSpan = document.getElementById('hintText');
            if (!hintSpan) return;
            if (state && state.coins >= 20 && !state.hintUsed && !state.gameCompleted && !state.gameTimeout) {
                hintSpan.textContent = t('hintText');
            } else if (state && state.hintUsed) {
                hintSpan.textContent = t('hintUsed');
            } else if (state && state.coins < 20) {
                hintSpan.textContent = t('hintNeed');
            } еще {
                hintSpan.textContent = t('hintText');
            }
        }

        function updateWinText() {
            const el = document.getElementById('winText');
            if (!el) return;
            const moves = document.getElementById('winMoves')?.textContent || '0';
            const time = document.getElementById('winTime')?.textContent || '0';
            el.textContent = t('winText').replace('{moves}', moves).replace('{time}', time);
        }

        function updatePageIndicator() {
            const el = document.getElementById('pageIndicator');
            if (!el) return;
            const parts = el.textContent.split(' ');
            if (parts.length >= 3) {
                el.textContent = t('pageLabel') + ' ' + parts[1] + ' / ' + parts[3];
            }
        }

        function toggleLanguage() {
            currentLang = (currentLang === 'en') ? 'ру': 'эн';
            пытаться {
                localStorage.setItem('pairgo_lang', currentLang);
            } catch (e) {}
            updateAllTexts();
            // Обновить названия магазинов
            renderShop();
            // Кнопки обновления уровня (сочетают метки)
            renderLevels();
        }

        // ---------- ЗВУКИ ----------
        const SOUNDS = {
            match: 'https://www.image2url.com/r2/default/audio/1783345149858-cb36248f-7a37-4e02-95d4-c2db864eb7ab.mp3',
            ошибка: 'https://www.image2url.com/r2/default/audio/1783344966837-f4a20d59-8ffe-4a3b-b996-e88b9fb30232.mp3'
        };

        function playSound(type) {
            пытаться {
                const audio = new Audio(SOUNDS[type]);
                audio.volume = 0.6;
                audio.play().catch(() => {});
            } catch (e) {}
        }

        function vibrate() {
            пытаться {
                if (navigator.vibrate) navigator.vibrate(30);
            } catch (e) {}
        }

        // ---------- ВСПЛЕСК ----------
        (function splash() {
            const splashEl = document.getElementById('splashScreen');
            const progressBar = document.getElementById('progressBar');
            const progressText = document.getElementById('progressText');
            const appEl = document.getElementById('app');

            пусть прогресс равен 0;
            const duration = 3000;
            const interval = 30;
            const steps = duration / interval;
            пусть currentStep = 0;

            const timer = setInterval(() => {
                currentStep++;
                progress = Math.min(100, (currentStep / steps) * 100);
                progressBar.style.width = progress + '%';
                progressText.textContent = Math.round(progress) + '%';

                if (progress >= 100) {
                    clearInterval(timer);
                    splashEl.classList.add('hidden');
                    appEl.style.display = 'block';
                    initGame();
                }
            }, интервал);
        })();

        // ---------- ОСНОВНАЯ ИГРА ----------
        function initGame() {
            'use strict';

            // Загрузить сохраненный язык
            пытаться {
                const saved = localStorage.getItem('pairgo_lang');
                if (saved === 'en' || saved === 'ru') currentLang = saved;
            } catch (e) {}

            const THEMES = {
                'фрукты': {
                    имя: currentLang === 'en'? 'рџЌЋ Фрукты и Овощи' : 'рџЌЋ Р¤СЂСѓРєС‚С‹ & РћРІРѕС‰Рё',
                    смайлы: ['рџЌЋ', 'рџЌЊ', 'рџЌ‡', 'рџЌЉ', 'рџЌ'', 'рџЌ‰', 'рџЌ'', 'рџЌ'', 'рџҐќ', 'рџЌЌ', 'рџҐ', 'рџЌ‹', 'рџЌ€', 'рџЌЏ', 'рџЌђ', 'рџҐ'', 'рџ«ђ',
                        'рџЌ†', 'рџҐ•', 'рџЊЅ', 'рџ«'', 'рџ§…', 'рџ§„', 'рџҐ¦', 'рџҐ¬', 'рџҐ'', 'рџЊ¶пёЏ', 'рџЌ„', 'рџҐњ', 'рџЊ°'
                    ],
                    цена: 0,
                    по умолчанию: true,
                    тип: 'большой'
                },
                'животные': {
                    имя: currentLang === 'en'? 'рџђѕ Животные' : 'рџђѕ Р–РёРІРѕС‚РЅС‹Рµ',
                    смайлы: ['рџђ¶', 'рџђ±', 'рџђ', 'рџђ№', 'рџђ°', 'рџ¦Љ', 'рџђ''', 'рџђј', 'рџђЁ', 'рџђЇ', 'рџ¦Ѓ', 'рџђ®', 'рџђ·', 'рџђё', 'рџђµ', 'рџђ''', 'рџђ§',
                        'рџђ¦', 'рџ¦†', 'рџ¦‰', 'рџ¦‡', 'рџђє', 'рџђ—', 'рџђґ', 'рџ¦„', 'рџђќ', 'рџђ›', 'рџ¦‹', 'рџђЊ', 'рџђћ', 'рџђњ', 'рџ¦—', 'рџ¦‚', 'рџђў',
                        'рџђЌ', 'рџ¦Ћ', 'рџ¦Ў', 'рџ¦•', 'рџђ™', 'рџ¦'', 'рџ¦ђ', 'рџ¦Ђ', 'рџђЎ', 'рџђ', 'рџђџ', 'рџђ¬', 'рџђі', 'рџђ‹', 'рџ¦€', 'рџђЉ'
                    ],
                    цена: 50,
                    тип: 'большой'
                },
                'флаги': {
                    имя: currentLang === 'en'? 'рџЏіпёЏ Флаги стран' : 'рџЏіпёЏ Р¤Р»Р°РіРё СЃС‚СЂР°РЅ',
                    смайлы: ['рџ‡єрџ‡ё', 'рџ‡¬рџ‡§', 'рџ‡«рџ‡·', 'рџ‡©рџ‡Є', 'рџ‡®рџ‡№', 'рџ‡Єрџ‡ё', 'рџ‡µрџ‡№', 'рџ‡ірџ‡±', 'рџ‡§рџ‡Є', 'рџ‡Ёрџ‡', 'рџ‡¦рџ‡№', 'рџ‡ёрџ‡Є', 'рџ‡ірџ‡ґ', 'рџ‡©рџ‡°',
                        'рџ‡«рџ‡®', 'рџ‡®рџ‡ё', 'рџ‡·рџ‡є', 'рџ‡Ёрџ‡і', 'рџ‡Їрџ‡µ', 'рџ‡°рџ‡·', 'рџ‡®рџ‡і', 'рџ‡§рџ‡·', 'рџ‡¦рџ‡·', 'рџ‡Ірџ‡Ѕ', 'рџ‡Ёрџ‡¦', 'рџ‡¦рџ‡є', 'рџ‡ірџ‡ї', 'рџ‡їрџ‡¦',
                        'рџ‡Єрџ‡¬', 'рџ‡®рџ‡±'
                    ],
                    цена: 100,
                    тип: 'флаг'
                },
                'космос': {
                    имя: currentLang === 'en'? 'рџљЂ Космос' : 'рџљЂ РљРѕСЃРјРѕСЃ',
                    смайлы: ['рџљЂ', 'рџи', 'рџЊЌ', 'рџЊ•', 'вђ', 'в˜ЂпёЏ', 'рџЊ™', 'рџЄђ', 'рџЊџ', 'вњЁ', 'рџ'«', 'рџЊЊ', 'рџЊ', 'в˜№пёЏ', 'рџ›°пёЏ', 'рџ'Ѕ', 'рџЄђ',
                        'рџЊћ', 'пџЊ›', 'пџЊњ', 'рџЊќ', 'рџЊљ', 'рџЊ'', 'рџЊ'', 'рџЊ'', 'рџЊ''', 'рџЊ–', 'рџЊ—', 'рџЊ˜', 'рџЊЋ', 'рџЊЏ'
                    ],
                    цена: 60,
                    тип: 'большой'
                },
                'символы': {
                    имя: currentLang === 'en'? 'рџЋ Символы Emoji': 'рџЋ РРјРѕРґР·Рё-РїРµСЂСЃРѕР°Р¶Рё',
                    смайлы: ['рџ˜Ђ', 'рџ˜Ћ', 'рџ¤©', 'рџ˜Ќ', 'рџҐi', 'рџ¤”', 'рџ¤Ї', 'рџ˜±', 'рџ¤Ў', 'рџ'Ѕ', 'рџ¤–', 'рџЋѓ', 'рџ'»', 'рџ'Ђ', 'в˜пёЏ', 'рџ¦ё', 'рџ§™',
                        'рџ§љ', 'рџ§›', 'рџ§њ', 'рџ§ќ', 'пџ§ћ', 'рџ§џ', 'рџ'ѕ', 'рџ§', 'рџ'Ђ', 'рџ'Є', 'рџ¦ѕ', 'рџ¦ї', 'рџ•є'
                    ],
                    цена: 75,
                    тип: 'большой'
                }
            };

            function generateLevels() {
                const levels = [];
                for (let i = 0; i < 150; i++) {
                    пусть пары;
                    if (i < 20) pairs = 2 + Math.floor(i / 4);
                    иначе, если (i < 40) pairs = 5 + Math.floor((i - 20) / 4);
                    иначе, если (i < 60) pairs = 8 + Math.floor((i - 40) / 4);
                    иначе, если (i < 80) pairs = 11 + Math.floor((i - 60) / 4);
                    else if (i < 100) pairs = 14 + Math.floor((i - 80) / 4);
                    else if (i < 120) pairs = 17 + Math.floor((i - 100) / 4);
                    иначе pairs = 20 + Math.floor((i - 120) / 4);
                    pairs = Math.min(pairs, 30);
                    const timeBonus = 5 + Math.floor(i / 5);
                    levels.push({
                        пары: пары,
                        имя: 'рџЏ† ' + (i + 1),
                        timeBonus: timeBonus
                    });
                }
                уровни доходности;
            }

            const LEVELS = generateLevels();

            пусть состояние = {
                текущий уровень: 0,
                unlockedLevel: 0,
                монет: 0,
                activeTheme: 'fruits',
                ownedThemes: ['fruits'],
                карты: [],
                flippedCards: [],
                matchedPairs: 0,
                ходов: 0,
                таймер: 0,
                timeLimit: 0,
                timerInterval: null,
                isLocked: false,
                gameCompleted: false,
                gameTimeout: false,
                isFirstClick: true,
                текущая страница: 0,
                levelsPerPage: 10,
                hintUsed: false,
                dailyData: { lastClaim: null, streak: 0 }
            };

            const DAILY_REWARDS = [10, 15, 30, 50, 70, 100, 150];

            // Ссылки на DOM
            const лоббиScreen = document.getElementById('lobbyScreen');
            const levelSelectScreen = document.getElementById('levelSelectScreen');
            const shopScreen = document.getElementById('shopScreen');
            const gameScreen = document.getElementById('gameScreen');
            const levelGrid = document.getElementById('levelGrid');
            const shopGrid = document.getElementById('shopGrid');
            const gameTable = document.getElementById('gameTable');
            const currentLevelDisplay = document.getElementById('currentLevelDisplay');
            const movesDisplay = document.getElementById('movesDisplay');
            const timerDisplay = document.getElementById('timerDisplay');
            const timeLimitDisplay = document.getElementById('timeLimitDisplay');
            const timerContainer = document.getElementById('timerContainer');
            const winMessage = document.getElementById('winMessage');
            const timeoutMessage = document.getElementById('timeoutMessage');
            const winMoves = document.getElementById('winMoves');
            const winTime = document.getElementById('winTime');
            const winCoins = document.getElementById('winCoins');
            const nextLevelBtn = document.getElementById('nextLevelBtn');
            const retryTimeoutBtn = document.getElementById('retryTimeoutBtn');
            const resetGameBtn = document.getElementById('resetGameBtn');
            const hintBtn = document.getElementById('hintBtn');
            const backToLevelsBtn = document.getElementById('backToLevelsBtn');
            const backToLobbyBtn = document.getElementById('backToLobbyBtn');
            const backToLobbyFromShopBtn = document.getElementById('backToLobbyFromShopBtn');
            const goToTablesBtn = document.getElementById('goToTablesBtn');
            const goToShopBtn = document.getElementById('goToShopBtn');
            const unlockedCount = document.getElementById('unlockedCount');
            const totalLevels = document.getElementById('totalLevels');
            const coinDisplay = document.getElementById('coinDisplay');
            const coinDisplayLevels = document.getElementById('coinDisplayLevels');
            const coinDisplayShop = document.getElementById('coinDisplayShop');
            const coinDisplayGame = document.getElementById('coinDisplayGame');
            const prevPageBtn = document.getElementById('prevPageBtn');
            const nextPageBtn = document.getElementById('nextPageBtn');
            const pageIndicator = document.getElementById('pageIndicator');
            const dailyBanner = document.getElementById('dailyBanner');

            const settingsModal = document.getElementById('settingsModal');
            const settingsBtn = document.getElementById('settingsBtn');
            const closeSettingsBtn = document.getElementById('closeSettingsBtn');
            const langToggleBtn = document.getElementById('langToggleBtn');

            const privacyPolicyBtn = document.getElementById('privacyPolicyBtn');
            const termsBtn = document.getElementById('termsBtn');
            const privacyPolicyWrapper = document.getElementById('privacyPolicyWrapper');
            const termsWrapper = document.getElementById('termsWrapper');
            const closePrivacyBtn = document.getElementById('closePrivacyBtn');
            const closeTermsBtn = document.getElementById('closeTermsBtn');

            // ---------- НАСТРОЙКИ ----------
            langToggleBtn.addEventListener('click', toggleLanguage);

            function closeAllWrappers() {
                privacyPolicyWrapper.classList.add('hidden');
                termsWrapper.classList.add('hidden');
            }

            settingsBtn.addEventListener('click', function() {
                settingsModal.classList.add('active');
                closeAllWrappers();
                updateAllTexts();
            });

            closeSettingsBtn.addEventListener('click', function() {
                settingsModal.classList.remove('active');
                closeAllWrappers();
            });

            settingsModal.addEventListener('click', function(e) {
                if (e.target === settingsModal) {
                    settingsModal.classList.remove('active');
                    closeAllWrappers();
                }
            });

            privacyPolicyBtn.addEventListener('click', function() {
                if (privacyPolicyWrapper.classList.contains('hidden')) {
                    closeAllWrappers();
                    privacyPolicyWrapper.classList.remove('hidden');
                } еще {
                    privacyPolicyWrapper.classList.add('hidden');
                }
            });

            closePrivacyBtn.addEventListener('click', function() {
                privacyPolicyWrapper.classList.add('hidden');
            });

            termsBtn.addEventListener('click', function() {
                if (termsWrapper.classList.contains('hidden')) {
                    closeAllWrappers();
                    termsWrapper.classList.remove('hidden');
                } еще {
                    termsWrapper.classList.add('hidden');
                }
            });

            closeTermsBtn.addEventListener('click', function() {
                termsWrapper.classList.add('hidden');
            });

            // ---------- СОХРАНИТЬ / ЗАГРУЗИТЬ ----------
            function saveProgress() {
                пытаться {
                    const data = {
                        unlockedLevel: state.unlockedLevel,
                        монеты: state.coins,
                        activeTheme: state.activeTheme,
                        ownedThemes: state.ownedThemes,
                        dailyData: state.dailyData
                    };
                    localStorage.setItem('pairgo_progress', JSON.stringify(data));
                } catch (e) {}
            }

            function loadProgress() {
                пытаться {
                    const raw = localStorage.getItem('pairgo_progress');
                    если (сырой) {
                        const data = JSON.parse(raw);
                        state.unlockedLevel = data.unlockedLevel || 0;
                        state.coins = data.coins || 0;
                        state.activeTheme = data.activeTheme || 'fruits';
                        state.ownedThemes = data.ownedThemes || ['fruits'];
                        state.dailyData = data.dailyData || { lastClaim: null, streak: 0 };
                        if (!state.ownedThemes.includes(state.activeTheme)) {
                            state.activeTheme = 'fruits';
                        }
                    }
                } catch (e) {}
            }

            // ---------- ЕЖЕДНЕВНЫЙ БОНУС ----------
            function getToday() { return new Date().toDateString(); }

            function updateDailyBanner() {
                const today = getToday();
                const lastClaim = state.dailyData.lastClaim;
                const streak = state.dailyData.streak || 0;

                if (lastClaim) {
                    const lastDate = new Date(lastClaim);
                    const now = new Date();
                    const diffDays = Math.floor((now - lastDate) / (1000 * 60 * 60 * 24));
                    if (diffDays > 1) {
                        state.dailyData.streak = 0;
                        state.dailyData.lastClaim = null;
                        saveProgress();
                    }
                }

                const currentStreak = state.dailyData.streak || 0;
                const dayIndex = Math.min(currentStreak, 6);
                const reward = DAILY_REWARDS[dayIndex];
                const isClaimed = lastClaim === today;

                const dayLabel = t('dailyDay');
                const claimedLabel = t('dailyClaimed');
                const tomorrowLabel = t('dailyTomorrow');
                const rewardLabel = t('dailyReward');
                const claimLabel = t('dailyClaim');

                если (isClaimed) {
                    dailyBanner.innerHTML =
                        '<span class="day-text">рџЋЃ ' + dayLabel + ' ' + (currentStreak + 1) + '</span>' +
                        '<span class="claimed-text">вњ… ' + claimedLabel + ' ' + reward + ' рџЄ™</span>' +
                        '<span class="reward-text">' + tomorrowLabel + ': ' + DAILY_REWARDS[Math.min(currentStreak + 1, 6)] +
                        ' рџЄ™</span>';
                } еще {
                    dailyBanner.innerHTML =
                        '<span class="day-text">рџЋЃ ' + dayLabel + ' ' + (currentStreak + 1) + '</span>' +
                        '<span class="reward-text">' + rewardLabel + ': ' + reward + ' рџЄ™</span>' +
                        '<button class="claim-btn" id="claimDailyBtn">' + claimLabel + '</button>';
                    document.getElementById('claimDailyBtn').addEventListener('click', function() {
                        state.coins += reward;
                        state.dailyData.lastClaim = today;
                        state.dailyData.streak = (state.dailyData.streak || 0) + 1;
                        saveProgress();
                        updateCoinDisplays();
                        updateDailyBanner();
                    });
                }
            }

            // ---------- ПОМОЩНИКИ ----------
            function shuffle(arr) {
                for (let i = arr.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [arr[i], arr[j]] = [arr[j], arr[i]];
                }
                вернуть arr;
            }

            function getCardEmojis(count, theme) {
                const themeData = THEMES[theme];
                if (!themeData) return [];
                const shuffled = shuffle([...themeData.emojis]);
                return shuffled.slice(0, count);
            }

            function getThemeType(theme) {
                return THEMES[theme] && THEMES[theme].type || 'big';
            }

            function getLevelTimeLimit(levelIndex) {
                const level = LEVELS[levelIndex];
                const baseTime = level.pairs * 3 + 5;
                константный бонус = level.timeBonus || 5;
                return baseTime + bonus;
            }

            function getCoinsForLevel(levelIndex {
                const pairs = LEVELS[levelIndex].pairs;
                return Math.floor(pairs * 2) + 5;
            }

            function getCardSizeClass(pairs) {
                Если количество пар <= 3, вернуть '';
                Если пар <= 5, вернуть '';
                Если количество пар <= 8, вернуть '';
                возвращаться '';
            }

            // ---------- ОБНОВЛЕНИЯ ИНТЕРФЕЙСА ----------
            function updateCoinDisplays() {
                const coins = state.coins;
                coinDisplay.textContent = монеты;
                coinDisplayLevels.textContent = монеты;
                coinDisplayShop.textContent = монеты;
                coinDisplayGame.textContent = монеты;
                updateHintButtonText();
            }

            function renderLevels() {
                const start = state.currentPage * state.levelsPerPage;
                const end = Math.min(start + state.levelsPerPage, LEVELS.length);
                const totalPages = Math.ceil(LEVELS.length / state.levelsPerPage);

                levelGrid.innerHTML = '';
                for (let i = start; i < end; i++) {
                    const level = LEVELS[i];
                    const isUnlocked = i <= state.unlockedLevel;
                    const isActive = i === state.currentLevel;
                    const isCompleted = i < state.unlockedLevel;
                    const btn = document.createElement('button');
                    btn.className =
                        'level-btn' +
                        (isActive ? ' active' : '') +
                        (!isUnlocked ? ' locked' : '') +
                        (isCompleted && isUnlocked ? ' completed' : '');
                    const парыLabel = currentLang === 'en'? 'пары' : 'Нет';
                    btn.innerHTML =
                        '<div class="text-lg">' + (isUnlocked ? (isCompleted ? 'вњ…' : 'рџџў') : 'рџ”'') + '</div>' +
                        '<div class="font-bold text-sm">' + level.name + '</div>' +
                        '<div class="text-xs text-gray-400">' + level.pairs + ' ' + pairsLabel + '</div>' +
                        '<div class="text-xs text-yellow-400">вЏ±пёЏ ' + getLevelTimeLimit(i) + 's</div>' +
                        '<div class="text-xs text-yellow-400">рџЄ™ +' + getCoinsForLevel(i) + '</div>';
                    if (isUnlocked) {
                        btn.onclick = function() { startGame(i); };
                    } еще {
                        btn.title = currentLang === 'en' ? 'Завершить предыдущий уровень': 'Пройти предыдущий уровень';
                    }
                    levelGrid.appendChild(btn);
                }

                const pageLabel = t('pageLabel');
                pageIndicator.textContent = pageLabel + ' ' + (state.currentPage + 1) + ' / ' + totalPages;
                prevPageBtn.disabled = state.currentPage === 0;
                nextPageBtn.disabled = state.currentPage >= totalPages - 1;

                unlockedCount.textContent = Math.min(state.unlockedLevel + 1, LEVELS.length);
                totalLevels.textContent = LEVELS.length;
                updateCoinDisplays();
            }

            function renderShop() {
                shopGrid.innerHTML = '';
                Object.entries(THEMES).forEach(function(entry {
                    const key = entry[0];
                    const theme = entry[1];
                    const isOwned = state.ownedThemes.includes(key);
                    const isActive = state.activeTheme === key;
                    const isFlag = theme.type === 'flag';
                    const prev iewClass = isFlag ? 'preview-flag' : 'preview-emoji';
                    let previewEmojis = '';
                    for (let i = 0; i < Math.min(5, theme.emojis.length); i++) {
                        previewEmojis += '<span class="' + previewClass + '">' + theme.emojis[i] + '</span>';
                    }

                    const div = document.createElement('div');
                    div.className = 'shop-item' +
                        (isOwned ? ' owned' : '') +
                        (isActive ? ' active' : '');
                    div.innerHTML =
                        '<div class="text-center mb-2">' + previewEmojis + '</div>' +
                        '<div class="font-bold text-center text-sm">' + theme.name + '</div>' +
                        '<div class="text-center mt-2 text-sm">' +
                        (isActive ? 'вњ… ' + t('active') :
                            isOwned ? 'рџ”“ ' + t('owned') :
                            'рџЄ™ ' + theme.price + ' ' + t('coinsShort')) +
                        '</div>' +
                        '<button class="mt-3 w-full py-2 rounded-lg font-bold transition ' +
                        (isActive ? 'bg-green-500 cursor-default' : isOwned ? 'bg-blue-500 hover:bg-blue-600' :
                            'bg-yellow-500 hover:bg-yellow-400 text-gray-900') + '" ' +
                        (isActive ? 'disabled' : '') +
                        ' onclick="window._shopAction(\'' + key + '\')">' +
                        (isActive ? t('active') :
                            isOwned ? t('select') :
                            t('купить')) +
                        '</button>';
                    shopGrid.appendChild(div);
                });
                updateCoinDisplays();
            }

            window._shopAction = function(themeKey) {
                const theme = THEMES[themeKey];
                if (!theme) return;

                if (state.activeTheme === themeKey) return;

                if (state.ownedThemes.includes(themeKey)) {
                    state.activeTheme = themeKey;
                    saveProgress();
                    renderShop();
                    возвращаться;
                }

                if (state.coins >= theme.price) {
                    state.coins -= theme.price;
                    state.ownedThemes.push(themeKey);
                    state.activeTheme = themeKey;
                    saveProgress();
                    renderShop();
                    createConfetti(10);
                } еще {
                    alert(currentLang === 'en' ? 'ќЊ Недостаточно монет!' : 'вќЊ РќРµРѕСЃС‚Р°С‚РѕС‡РЅРѕ РјРѕРЅРµС‚!');
                }
            };

            // ---------- ИГРА ----------
            function startGame(levelIndex) {
                if (levelIndex > state.unlockedLevel) return;

                if (state.timerInterval) {
                    clearInterval(state.timerInterval);
                    state.timerInterval = null;
                }

                state.currentLevel = levelIndex;
                state.matchedPairs = 0;
                state.moves = 0;
                state.timer = 0;
                state.timeLimit = getLevelTimeLimit(levelIndex);
                state.isLocked = false;
                state.gameCompleted = false;
                state.gameTimeout = false;
                state.flippedCards = [];
                state.isFirstClick = true;
                state.hintUsed = false;

                const level = LEVELS[levelIndex];
                const totalCards = level.pairs * 2;
                const emojis = getCardEmojis(level.pairs, state.activeTheme);
                let deck = [];
                emojis.forEach(function(emoji) { deck.push(emoji, emoji); });
                deck = shuffle(deck);

                state.cards = deck.map(function(emoji, idx) {
                    return { id: idx, emoji: emoji, flipped: false, matched: false };
                });

                renderGame();
                showScreen('game');
                updateStats();
                timeLimitDisplay.textContent = state.timeLimit;
                timerContainer.className = 'bg-white/10 px-4 py-2 rounded-full text-sm';

                winMessage.classList.add('hidden');
                timeoutMessage.classList.add('hidden');
                updateTimerDisplay();
                updateCoinDisplays();

                hintBtn.disabled = false;
                const hintSpan = document.getElementById('hintText');
                if (hintSpan) hintSpan.textContent = t('hintText');
            }

            function renderGame() {
                gameTable.innerHTML = '';
                const level = LEVELS[state.currentLevel];
                const pairs = level.pairs;
                const themeType = getThemeType(state.activeTheme);

                let cols = Math.ceil(Math.sqrt(state.cards.length));
                if (pairs <= 3) cols = Math.min(4, state.cards.length);
                else if (pairs <= 5) cols = Math.min(5, state.cards.length);
                else if (pairs <= 8) cols = Math.min(6, state.cards.length);
                else if (pairs <= 12) cols = Math.min(7, state.cards.length);
                else if (pairs <= 18) cols = Math.min(8, state.cards.length);
                else if (pairs <= 24) cols = Math.min(9, state.cards.length);
                else cols = Math.min(10, state.cards.length);

                gameTable.style.display = 'grid';
                gameTable.style.gridTemplateColumns = 'repeat(' + cols + ', 1fr)';
                gameTable.style.gap = '8px';
                gameTable.style.justifyItems = 'center';
                gameTable.style.width = '100%';
                gameTable.style.maxWidth = '100%';

                state.cards.forEach(function(card, index) {
                    const cardDiv = document.createElement('div');
                    cardDiv.className = 'card' +
                        (card.flipped ? ' flipped' : '') +
                        (card.matched ? ' matched' : '');
                    cardDiv.dataset.index = index;
                    cardDiv.innerHTML =
                        '<div class="card-inner">' +
                        '<div class="card-back"></div>' +
                        '<div class="card-front">' + card.emoji + '</div>' +
                        '</div>';
                    if (!card.matched) {
                        cardDiv.addEventListener('click', function() { onCardClick(index); });
                    }
                    gameTable.appendChild(cardDiv);
                });

                currentLevelDisplay.textContent = state.currentLevel + 1;
            }

            функция updateStats() {
                movesDisplay.textContent = state.moves;
                updateTimerDisplay();
            }

            function updateTimerDisplay() {
                const remaining = Math.max(0, state.timeLimit - state.timer);
                timerDisplay.textContent = state.timer;
                if (remaining <= 5 && !state.gameCompleted && !state.gameTimeout) {
                    timerContainer.className = 'bg-white/10 px-4 py-2 rounded-full text-sm timer-warning';
                } еще {
                    timerContainer.className = 'bg-white/10 px-4 py-2 rounded-full text-sm';
                }
            }

            function onCardClick(index) {
                const card = state.cards[index];
                if (state.isLocked || card.flipped || card.matched || state.gameCompleted || state.gameTimeout) return;

                if (state.isFirstClick) {
                    state.isFirstClick = false;
                    state.timerInterval = setInterval(function() {
                        state.timer++;
                        updateTimerDisplay();
                        if (state.timer >= state.timeLimit && !state.gameCompleted) {
                            clearInterval(state.timerInterval);
                            state.timerInterval = null;
                            state.gameTimeout = true;
                            state.isLocked = true;
                            timeoutMessage.classList.remove('hidden');
                            state.cards.forEach(function(c, i) {
                                if (!c.matched) {
                                    c.flipped = false;
                                    updateCardDOM(i);
                                }
                            });
                            document.querySelectorAll('.card:not(.matched)').forEach(function(el) {
                                el.classList.add('disabled');
                            });
                        }
                    }, 1000);
                }

                if (state.gameTimeout) return;

                card.flipped = true;
                state.flippedCards.push(index);
                updateCardDOM(index);

                if (state.flippedCards.length === 2) {
                    state.moves++;
                    movesDisplay.textContent = state.moves;
                    state.isLocked = true;

                    const idx1 = state.flippedCards[0];
                    const idx2 = state.flippedCards[1];
                    const card1 = state.cards[idx1];
                    const card2 = state.cards[idx2];

                    if (card1.emoji === card2.emoji) {
                        playSound('match');
                        вибрировать();
                        card1.matched = true;
                        card2.matched = true;
                        state.matchedPairs++;
                        state.flippedCards = [];
                        state.isLocked = false;
                        updateCardDOM(idx1);
                        updateCardDOM(idx2);

                        const level = LEVELS[state.currentLevel];
                        if (state.matchedPairs === level.pairs) {
                            winGame();
                        }
                    } еще {
                        playSound('fail');
                        setTimeout(function() {
                            if (!state.gameCompleted && !state.gameTimeout) {
                                card1.flipped = false;
                                card2.flipped = false;
                                state.flippedCards = [];
                                state.isLocked = false;
                                updateCardDOM(idx1);
                                updateCardDOM(idx2);
                            }
                        }, 700);
                    }
                }
            }

            function updateCardDOM(index) {
                const card = state.cards[index];
                const cardElements = gameTable.querySelectorAll('.card');
                if (index < cardElements.length) {
                    const el = cardElements[index];
                    el.className = 'card' +
                        (card.flipped ? ' flipped' : '') +
                        (card.matched ? ' matched' : '');
                    if (card.matched) {
                        el.style.pointerEvents = 'none';
                    } else if (state.gameTimeout) {
                        el.style.pointerEvents = 'none';
                        el.classList.add('disabled');
                    } еще {
                        el.style.pointerEvents = 'авто';
                    }
                }
            }

            function useHint() {
                if (state.coins < 20 || state.hintUsed || state.gameCompleted || state.gameTimeout) return;
                if (state.isLocked) return;

                const unmatched = state.cards.filter(function(c) { return !c.matched && !c.flipped; });
                если (unmatched.length < 2) return;

                let pair = [];
                for (let i = 0; i < unmatched.length; i++) {
                    for (let j = i + 1; j < unmatched.length; j++) {
                        if (unmatched[i].emoji === unmatched[j].emoji) {
                            пара = [несоответствующая[i], несоответствующая[j]];
                            перерыв;
                        }
                    }
                    if (pair.length) break;
                }

                if (pair.length === 0) return;

                state.coins -= 20;
                state.hintUsed = true;
                saveProgress();
                updateCoinDisplays();
                updateHintButtonText();

                const idx1 = state.cards.indexOf(pair[0]);
                const idx2 = state.cards.indexOf(pair[1]);

                pair[0].flipped = true;
                pair[1].flipped = true;
                updateCardDOM(idx1);
                updateCardDOM(idx2);

                setTimeout(function() {
                    if (!state.gameCompleted && !state.gameTimeout) {
                        pair[0].flipped = false;
                        pair[1].flipped = false;
                        updateCardDOM(idx1);
                        updateCardDOM(idx2);
                    }
                }, 2000);
            }

            function winGame() {
                state.gameCompleted = true;
                if (state.timerInterval) {
                    clearInterval(state.timerInterval);
                    state.timerInterval = null;
                }

                const coinsEarned = getCoinsForLevel(state.currentLevel);
                state.coins += coinsEarned;

                if (state.currentLevel + 1 > state.unlockedLevel && state.currentLevel + 1 < LEVELS.length) {
                    state.unlockedLevel = state.currentLevel + 1;
                }

                saveProgress();

                winMoves.textContent = state.moves;
                winTime.textContent = state.timer;
                winCoins.textContent = coinsEarned;

                const winTextEl = document.getElementById('winText');
                winTextEl.textContent = t('winText').replace('{moves}', state.moves).replace('{time}', state.timer);

                winMessage.classList.remove('hidden');

                if (state.currentLevel + 1 < LEVELS.length) {
                    nextLevelBtn.style.display = 'inline-block';
                    nextLevelBtn.onclick = function() {
                        if (state.currentLevel + 1 <= state.unlockedLevel) {
                            startGame(state.currentLevel + 1);
                        }
                    };
                } еще {
                    nextLevelBtn.style.display = 'none';
                }

                createConfetti(40);
                updateCoinDisplays();
                updateHintButtonText();
            }

            function createConfetti(count {
                count = count || 30;
                const colors = ['#ff0', '#f0f', '#0ff', '#f44', '#4f4', '#44f', '#ffa500', '#ff69b4'];
                for (let i = 0; i < count; i++) {
                    const el = document.createElement('div');
                    el.style.cssText =
                        'позиция: фиксированная;' +
                        'ширина: ' + (6 + Math.random() * 8) + 'px;' +
                        'высота: ' + (6 + Math.random() * 8) + 'px;' +
                        'background: ' + colors[Math.floor(Math.random() * colors.length)] + ';' +
                        'left: ' + (Math.random() * 100) + 'vw;' +
                        'top: -20px;' +
                        'border-radius: ' + (Math.random() > 0.5 ? '50%' : '2px') + ';' +
                        'pointer-events: none;' +
                        'z-индекс: 9999;' +
                        'opacity: ' + (0.7 + Math.random() * 0.3) + ';' +
                        'animation: confettiFall ' + (2 + Math.random() * 3) + 's linear forwards;' +
                        'transform: rotate(' + (Math.random() * 360) + 'deg);';
                    document.body.appendChild(el);
                    setTimeout(function() { el.remove(); }, 5000);
                }
            }

            // ---------- НАВИГАЦИЯ ----------
            function showScreen(screen) {
                lobbyScreen.classList.add('hidden');
                levelSelectScreen.classList.add('hidden');
                shopScreen.classList.add('hidden');
                gameScreen.classList.add('hidden');

                if (screen === 'lobby') {
                    lobbyScreen.classList.remove('hidden');
                    updateDailyBanner();
                    renderLevels();
                    updateCoinDisplays();
                    updateAllTexts();
                } else if (screen === 'levels') {
                    levelSelectScreen.classList.remove('hidden');
                    renderLevels();
                    updateCoinDisplays();
                    updateAllTexts();
                } else if (screen === 'shop') {
                    shopScreen.classList.remove('hidden');
                    renderShop();
                    updateCoinDisplays();
                    updateAllTexts();
                } else if (screen === 'game') {
                    gameScreen.classList.remove('hidden');
                    updateCoinDisplays();
                    updateHintButtonText();
                    updateAllTexts();
                }
            }

            function resetGame() {
                if (state.timerInterval) {
                    clearInterval(state.timerInterval);
                    state.timerInterval = null;
                }
                startGame(state.currentLevel);
            }

            hintBtn.addEventListener('click', useHint);

            goToTablesBtn.addEventListener('click', function() { state.currentPage = 0;
                showScreen('levels'); });
            goToShopBtn.addEventListener('click', function() { showScreen('shop'); });
            backToLobbyBtn.addEventListener('click', function() {
                if (state.timerInterval) { clearInterval(state.timerInterval);
                    state.timerInterval = null; }
                showScreen('лобби');
            });
            backToLobbyFromShopBtn.addEventListener('click', function() { showScreen('lobby'); });
            backToLevelsBtn.addEventListener('click', function() {
                if (state.timerInterval) { clearInterval(state.timerInterval);
                    state.timerInterval = null; }
                showScreen('levels');
            });
            resetGameBtn.addEventListener('click', resetGame);
            retryTimeoutBtn.addEventListener('click', resetGame);

            prevPageBtn.addEventListener('click', function() {
                if (state.currentPage > 0) {
                    state.currentPage--;
                    renderLevels();
                }
            });

            nextPageBtn.addEventListener('click', function() {
                const totalPages = Math.ceil(LEVELS.length / state.levelsPerPage);
                if (state.currentPage < totalPages - 1) {
                    state.currentPage++;
                    renderLevels();
                }
            });

            // ---------- Инициализация ----------
            функция init() {
                loadProgress();
                if (!state.ownedThemes.includes(state.activeTheme)) {
                    state.activeTheme = 'fruits';
                }
                if (state.unlockedLevel >= LEVELS.length) {
                    state.unlockedLevel = LEVELS.length - 1;
                }
                showScreen('лобби');
                renderLevels();
                updateCoinDisplays();
                updateAllTexts();
            }

            init();
        }
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Строительная смета с управлением перечнем работ</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        body {
            margin: 0;
            padding: 20px;
            background-color: #f5f5f5;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid #ddd;
        }
        .logo-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 200px;
        }
        .logo {
            width: 150px;
            height: 100px;
            background: #eee;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px dashed #ccc;
            margin-bottom: 10px;
            overflow: hidden;
            position: relative;
        }
        .logo img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
        }
        .logo-text-editable {
            position: absolute;
            bottom: 5px;
            width: 100%;
            text-align: center;
            font-size: 12px;
            cursor: text;
            border: 1px dashed transparent;
            padding: 2px;
        }
        .logo-text-editable:hover {
            border-color: #999;
            background: rgba(255,255,255,0.8);
        }
        .logo-upload {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .logo-upload-btn {
            padding: 6px 12px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            margin-top: 5px;
        }
        .logo-upload-btn:hover {
            background-color: #45a049;
        }
        h1 {
            margin: 0;
            color: #333;
            flex-grow: 1;
            text-align: center;
            padding: 0 20px;
        }
        .section {
            margin-bottom: 25px;
            border: 1px solid #e0e0e0;
            border-radius: 6px;
            padding: 15px;
            background: #fff;
        }
        .section-title {
            font-weight: bold;
            margin-bottom: 10px;
            color: #444;
            border-bottom: 1px solid #eee;
            padding-bottom: 5px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
        }
        .toggle-section {
            background: none;
            border: none;
            color: #2196F3;
            cursor: pointer;
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .section-content {
            margin-top: 15px;
            transition: max-height 0.3s ease, opacity 0.3s ease;
            max-height: 1000px;
            opacity: 1;
            overflow: hidden;
        }
        .section-content.hidden {
            max-height: 0;
            opacity: 0;
        }
        .form-row {
            display: flex;
            margin-bottom: 10px;
        }
        .form-group {
            flex: 1;
            margin-right: 15px;
        }
        .form-group:last-child {
            margin-right: 0;
        }
        label {
            display: block;
            margin-bottom: 5px;
            font-size: 14px;
            color: #666;
        }
        input[type="text"], input[type="tel"], input[type="date"], textarea {
            width: 100%;
            padding: 8px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 14px;
        }
        .attach-checkbox {
            display: flex;
            align-items: center;
            margin-top: 5px;
        }
        .attach-checkbox input {
            margin-right: 5px;
        }
        .attach-checkbox label {
            margin-bottom: 0;
            font-size: 13px;
            color: #666;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: left;
        }
        th {
            background-color: #f8f8f8;
            font-weight: bold;
            font-size: 14px;
        }
        input[type="number"] {
            width: 100%;
            border: none;
            padding: 5px;
            background: transparent;
        }
        select {
            width: 100%;
            padding: 5px;
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        .total-row {
            font-weight: bold;
            background-color: #f0f0f0;
        }
        .actions {
            margin-top: 20px;
            display: flex;
            justify-content: flex-end;
            gap: 10px;
        }
        button {
            padding: 10px 15px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 14px;
        }
        button:hover {
            background-color: #45a049;
        }
        .delete-btn {
            background-color: #f44336;
            padding: 5px 10px;
            font-size: 12px;
        }
        .delete-btn:hover {
            background-color: #d32f2f;
        }
        .add-btn {
            margin-top: 10px;
            background-color: #2196F3;
        }
        .add-btn:hover {
            background-color: #0b7dda;
        }
        #file-name {
            font-size: 12px;
            margin-top: 5px;
            color: #666;
            text-align: center;
        }
        .work-item {
            padding: 12px;
            border: 1px solid #eee;
            border-radius: 4px;
            margin-bottom: 8px;
            background: #fafafa;
            position: relative;
            transition: all 0.2s ease;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: grab;
        }
        .work-item:active {
            cursor: grabbing;
        }
        .work-item.dragging, tr.dragging {
            opacity: 0.5;
            background: #e3f2fd;
        }
        .work-list {
            max-height: 300px;
            overflow-y: auto;
            padding: 10px;
            margin-bottom: 10px;
        }
        .hidden {
            display: none;
        }
        .work-description {
            font-size: 13px;
            color: #666;
            margin-top: 5px;
        }
        .editable {
            cursor: text;
            border-bottom: 1px dashed #999;
            padding: 2px 4px;
            display: inline-block;
            min-width: 100px;
            font-weight: bold;
            text-transform: capitalize;
        }
        .editable:hover {
            background-color: #e6f7ff;
        }
        .edit-input {
            width: 100%;
            padding: 4px;
            border: 1px solid #2196F3;
            border-radius: 3px;
            font-size: 14px;
        }
        .work-actions {
            display: flex;
            gap: 5px;
            opacity: 0.7;
            transition: opacity 0.2s ease;
        }
        .work-item:hover .work-actions {
            opacity: 1;
        }
        .move-btn, .edit-work-btn, .delete-work-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 14px;
            padding: 4px;
            border-radius: 3px;
            width: 28px;
            height: 28px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .move-btn {
            color: #666;
            background: #eee;
        }
        .move-btn:hover {
            background: #e0e0e0;
        }
        .edit-work-btn {
            color: #2196F3;
            background: #e3f2fd;
        }
        .edit-work-btn:hover {
            background: #bbdefb;
        }
        .delete-work-btn {
            color: #f44336;
            background: #ffebee;
        }
        .delete-work-btn:hover {
            background: #ffcdd2;
        }
        .section-toggle-icon {
            transition: transform 0.3s ease;
        }
        .section-toggle-icon.collapsed {
            transform: rotate(-90deg);
        }
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        .section-controls {
            display: flex;
            gap: 10px;
        }
        .city-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 200px;
        }
        .city-input {
            width: 100%;
            text-align: center;
            font-weight: bold;
            margin-bottom: 10px;
        }
        .date-input {
            max-width: 150px;
        }
        .sub-work {
            padding-left: 20px;
            margin-top: 5px;
            border-left: 2px solid #eee;
        }
        .sub-work-input {
            font-size: 13px;
            padding: 4px;
            border: 1px dashed #ccc;
            border-radius: 3px;
            margin-top: 5px;
            width: 100%;
        }
        .sub-work-input:focus {
            border-color: #2196F3;
            outline: none;
        }
        .add-sub-work {
            font-size: 12px;
            color: #2196F3;
            cursor: pointer;
            margin-top: 5px;
            display: inline-block;
        }
        .add-sub-work:hover {
            text-decoration: underline;
        }
        .work-group {
            background-color: #f9f9f9;
            border-left: 3px solid #4CAF50;
            padding: 10px;
            margin-bottom: 10px;
        }
        .work-group-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 5px;
        }
        .work-group-title {
            font-weight: bold;
            cursor: text;
            border-bottom: 1px dashed #999;
            padding: 2px 4px;
            flex-grow: 1;
        }
        .work-group-title:hover {
            background-color: #e6f7ff;
        }
        .table-work-group {
            background-color: #f9f9f9;
        }
        .table-sub-work {
            padding-left: 30px;
            background-color: #f0f0f0;
        }
        .table-sub-work td:first-child {
            padding-left: 40px;
            font-style: italic;
        }
        .editable-cell {
            cursor: text;
            border-bottom: 1px dashed #999;
            padding: 2px 4px;
            min-width: 100px;
        }
        .editable-cell:hover {
            background-color: #e6f7ff;
        }
        .work-name-editable {
            cursor: text;
            border-bottom: 1px dashed #999;
            padding: 2px 4px;
            font-weight: bold;
            background: transparent;
            border: none;
            width: 100%;
        }
        .table-actions {
            display: flex;
            gap: 5px;
            justify-content: center;
        }
        .table-move-btn, .table-edit-btn, .table-delete-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 12px;
            padding: 3px;
            border-radius: 3px;
            width: 24px;
            height: 24px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .table-move-btn {
            color: #666;
            background: #eee;
        }
        .table-move-btn:hover {
            background: #e0e0e0;
        }
        .table-edit-btn {
            color: #2196F3;
            background: #e3f2fd;
        }
        .table-edit-btn:hover {
            background: #bbdefb;
        }
        .table-delete-btn {
            color: #f44336;
            background: #ffebee;
        }
        .table-delete-btn:hover {
            background: #ffcdd2;
        }
        .work-content {
            flex-grow: 1;
        }
        .print-value {
            display: none;
        }

        /* Стили для печати */
        @media print {
            body {
                background-color: white;
                padding: 0;
                margin: 0;
            }
            
            .container {
                max-width: 100%;
                box-shadow: none;
                border-radius: 0;
                padding: 10px;
            }
            
            /* Скрываем все ненужные элементы */
            .logo-upload,
            .toggle-section,
            .work-actions,
            .table-actions,
            .actions,
            .attach-checkbox,
            .add-btn,
            .add-sub-work,
            .section-title .toggle-section,
            input[type="file"],
            button,
            .work-item:hover,
            .editable:hover,
            .work-group-title:hover,
            .editable-cell:hover {
                display: none;
            }
            
            /* Убираем границы и тени */
            .section,
            .work-item,
            .work-group {
                border: none;
                box-shadow: none;
                background: transparent;
                margin-bottom: 15px;
            }
            
            /* Убираем пунктирные линии у редактируемых полей */
            .editable,
            .work-group-title,
            .editable-cell,
            .work-name-editable {
                border-bottom: none;
                cursor: default;
            }
            
            /* Стили для логотипа */
            .logo {
                border: none;
                background: transparent;
            }
            
            /* Стили для заголовков */
            h1 {
                font-size: 24px;
                margin-bottom: 20px;
                color: black;
            }
            
            .section-title span {
                font-size: 18px;
                font-weight: bold;
                color: black;
                border-bottom: 2px solid #333;
                padding-bottom: 5px;
                display: block;
                margin-bottom: 15px;
            }
            
            /* Стили для данных */
            .form-row {
                margin-bottom: 15px;
            }
            
            .form-group {
                margin-bottom: 10px;
            }
            
            label {
                font-weight: bold;
                color: black;
                margin-bottom: 3px;
            }
            
            input[type="text"],
            input[type="tel"],
            input[type="date"],
            .city-input {
                border: none;
                border-bottom: 1px solid #ccc;
                padding: 5px 0;
                background: transparent;
                color: black;
            }
            
            /* Стили для таблицы */
            table {
                width: 100%;
                border: 2px solid #333;
                margin-top: 20px;
            }
            
            th {
                background-color: #f0f0f0;
                color: black;
                border: 1px solid #333;
                font-weight: bold;
                padding: 8px;
            }
            
            td {
                border: 1px solid #333;
                padding: 8px;
                color: black;
            }
            
            .total-row {
                background-color: #e0e0e0;
            }
            
            .total-row td {
                font-weight: bold;
            }
            
            /* Скрываем элементы ввода в таблице и показываем значения */
            input[type="number"],
            select {
                display: none;
            }
            
            .print-value {
                display: block;
                color: black;
            }
            
            /* Стили для работы с данными */
            .work-item,
            .work-group {
                page-break-inside: avoid;
            }
            
            /* Убираем лишние отступы */
            .header {
                margin-bottom: 30px;
                padding-bottom: 20px;
                border-bottom: 2px solid #333;
            }
            
            /* Стили для даты и города */
            .city-container {
                align-items: flex-end;
            }
            
            .city-input {
                font-weight: bold;
                text-align: right;
            }
            
            /* Скрываем текст логотипа если есть изображение */
            .logo-text-editable {
                display: none;
            }
            
            .logo img {
                display: block;
                max-width: 120px;
                max-height: 80px;
            }
            
            #logo-text {
                display: none;
            }
        }

        @media (max-width: 768px) {
            table {
                font-size: 12px;
            }
            .form-row {
                flex-direction: column;
            }
            .form-group {
                margin-right: 0;
                margin-bottom: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="logo-container">
                <div class="logo" id="logo-placeholder">
                    <span id="logo-text">ЛОГОТИП</span>
                    <img id="logo-image" src="" alt="Логотип" style="display: none;">
                    <div class="logo-text-editable" contenteditable="true" id="logo-title">название логотипа</div>
                </div>
                <div class="logo-upload">
                    <input type="file" id="logo-upload-input" accept="image/*" style="display: none;">
                    <button class="logo-upload-btn" id="logo-upload-btn">Загрузить логотип</button>
                    <div id="file-name"></div>
                </div>
            </div>
            <h1>Строительная смета</h1>
            <div class="city-container">
                <input type="text" class="city-input" id="city-input" placeholder="город ______" value="г. Москва">
                <div class="form-group">
                    <label>Дата</label>
                    <input type="date" id="document-date" class="date-input">
                </div>
            </div>
        </div>

        <div class="section" id="contractor-section">
            <div class="section-title" onclick="toggleSection(event, 'contractor')">
                <span>Данные подрядчика</span>
                <button class="toggle-section">
                    <span class="section-toggle-icon">▼</span>
                    Скрыть
                </button>
            </div>
            <div class="section-content" id="contractor-content">
                <div class="form-row">
                    <div class="form-group">
                        <label>ФИО</label>
                        <input type="text" id="contractor-name" value="Иванов Иван Иванович">
                        <div class="attach-checkbox">
                            <input type="checkbox" id="attach-contractor-name" checked>
                            <label for="attach-contractor-name">Прикрепить к договору</label>
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Телефон</label>
                        <input type="tel" id="contractor-phone" value="89151578519">
                        <div class="attach-checkbox">
                            <input type="checkbox" id="attach-contractor-phone" checked>
                            <label for="attach-contractor-phone">Прикрепить к договору</label>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="section" id="client-section">
            <div class="section-title" onclick="toggleSection(event, 'client')">
                <span>Данные заказчика</span>
                <button class="toggle-section">
                    <span class="section-toggle-icon">▼</span>
                    Скрыть
                </button>
            </div>
            <div class="section-content" id="client-content">
                <div class="form-row">
                    <div class="form-group">
                        <label>ФИО</label>
                        <input type="text" id="client-name" style="text-transform: capitalize;">
                        <div class="attach-checkbox">
                            <input type="checkbox" id="attach-client-name">
                            <label for="attach-client-name">Прикрепить к договору</label>
                        </div>
                    </div>
                    <div class="form-group">
                        <label>Телефон</label>
                        <input type="tel" id="client-phone">
                        <div class="attach-checkbox">
                            <input type="checkbox" id="attach-client-phone">
                            <label for="attach-client-phone">Прикрепить к договору</label>
                        </div>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group" style="flex: 2;">
                        <label>Адрес объекта</label>
                        <input type="text" id="object-address">
                        <div class="attach-checkbox">
                            <input type="checkbox" id="attach-object-address">
                            <label for="attach-object-address">Прикрепить к договору</label>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="section" id="works-list-section">
            <div class="section-title" onclick="toggleSection(event, 'works-list')">
                <span>Этапы работ</span>
                <button class="toggle-section">
                    <span class="section-toggle-icon">▼</span>
                    Скрыть
                </button>
            </div>
            <div class="section-content" id="works-list-content">
                <div class="work-list" id="work-list">
                    <div class="work-item" data-id="1" draggable="true">
                        <div class="work-content">
                            <div class="editable" contenteditable="true">Демонтаж</div>
                            <div class="work-description">Описание отсутствует</div>
                        </div>
                        <div class="work-actions">
                            <button class="move-btn" onclick="moveWorkUp(this)" aria-label="Move up">↑</button>
                            <button class="move-btn" onclick="moveWorkDown(this)" aria-label="Move down">↓</button>
                            <button class="edit-work-btn" onclick="startEditing(this)" aria-label="Edit">✎</button>
                            <button class="delete-work-btn" onclick="deleteWork(this)" aria-label="Delete">✕</button>
                        </div>
                    </div>
                    <div class="work-item" data-id="2" draggable="true">
                        <div class="work-content">
                            <div class="editable" contenteditable="true">Малярные работы</div>
                            <div class="work-description">Окрашивание поверхностей</div>
                        </div>
                        <div class="work-actions">
                            <button class="move-btn" onclick="moveWorkUp(this)" aria-label="Move up">↑</button>
                            <button class="move-btn" onclick="moveWorkDown(this)" aria-label="Move down">↓</button>
                            <button class="edit-work-btn" onclick="startEditing(this)" aria-label="Edit">✎</button>
                            <button class="delete-work-btn" onclick="deleteWork(this)" aria-label="Delete">✕</button>
                        </div>
                    </div>
                    <div class="work-item" data-id="3" draggable="true">
                        <div class="work-content">
                            <div class="editable" contenteditable="true">Укладка Плитки</div>
                            <div class="work-description">Укладка керамической плитки</div>
                        </div>
                        <div class="work-actions">
                            <button class="move-btn" onclick="moveWorkUp(this)" aria-label="Move up">↑</button>
                            <button class="move-btn" onclick="moveWorkDown(this)" aria-label="Move down">↓</button>
                            <button class="edit-work-btn" onclick="startEditing(this)" aria-label="Edit">✎</button>
                            <button class="delete-work-btn" onclick="deleteWork(this)" aria-label="Delete">✕</button>
                        </div>
                    </div>
                </div>
                <div class="form-row">
                    <div class="form-group" style="flex: 2;">
                        <input type="text" id="new-work-name" placeholder="Название работы">
                    </div>
                    <div class="form-group" style="flex: 3;">
                        <input type="text" id="new-work-description" placeholder="Описание работы">
                    </div>
                    <div class="form-group">
                        <button id="add-new-work" class="add-btn" style="padding: 8px 12px;">Добавить</button>
                    </div>
                </div>
            </div>
        </div>

        <div class="section" id="stages-section">
            <div class="section-title" onclick="toggleSection(event, 'stages')">
                <span>Смета работ</span>
                <button class="toggle-section">
                    <span class="section-toggle-icon">▼</span>
                    Скрыть
                </button>
            </div>
            <div class="section-content" id="stages-content">
                <table id="works-table">
                    <thead>
                        <tr>
                            <th width="25%">Перечень работ</th>
                            <th width="12%">Ед. измерения</th>
                            <th width="10%">Объем</th>
                            <th width="10%">Цена</th>
                            <th width="10%">Скидка %</th>
                            <th width="13%">Сумма</th>
                            <th width="10%">Действия</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr class="table-work-group" draggable="true">
                            <td>
                                <div class="work-name-editable" contenteditable="true">Малярные работы</div>
                            </td>
                            <td></td>
                            <td></td>
                            <td></td>
                            <td></td>
                            <td></td>
                            <td class="table-actions">
                                <button class="table-move-btn" onclick="moveTableRowUp(this)" aria-label="Move up">↑</button>
                                <button class="table-move-btn" onclick="moveTableRowDown(this)" aria-label="Move down">↓</button>
                                <button class="table-edit-btn" onclick="editTableRow(this)" aria-label="Edit">✎</button>
                                <button class="table-delete-btn" onclick="deleteTableRow(this)" aria-label="Delete">✕</button>
                            </td>
                        </tr>
                        <tr class="table-sub-work" draggable="true">
                            <td>
                                <div class="editable-cell" contenteditable="true">Шпаклевка</div>
                            </td>
                            <td>
                                <select class="unit">
                                    <option>м²</option>
                                    <option>м³</option>
                                    <option>м.п.</option>
                                    <option>шт.</option>
                                    <option>час</option>
                                </select>
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" step="0.01" class="quantity" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" step="0.01" class="price" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" max="100" step="1" class="discount" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td class="sum">0.00</td>
                            <td class="table-actions">
                                <button class="table-move-btn" onclick="moveTableRowUp(this)" aria-label="Move up">↑</button>
                                <button class="table-move-btn" onclick="moveTableRowDown(this)" aria-label="Move down">↓</button>
                                <button class="table-edit-btn" onclick="editTableRow(this)" aria-label="Edit">✎</button>
                                <button class="table-delete-btn" onclick="deleteTableRow(this)" aria-label="Delete">✕</button>
                            </td>
                        </tr>
                        <tr class="table-sub-work" draggable="true">
                            <td>
                                <div class="editable-cell" contenteditable="true">Грунтовка</div>
                            </td>
                            <td>
                                <select class="unit">
                                    <option>м²</option>
                                    <option>м³</option>
                                    <option>м.п.</option>
                                    <option>шт.</option>
                                    <option>час</option>
                                </select>
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" step="0.01" class="quantity" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" step="0.01" class="price" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" max="100" step="1" class="discount" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td class="sum">0.00</td>
                            <td class="table-actions">
                                <button class="table-move-btn" onclick="moveTableRowUp(this)" aria-label="Move up">↑</button>
                                <button class="table-move-btn" onclick="moveTableRowDown(this)" aria-label="Move down">↓</button>
                                <button class="table-edit-btn" onclick="editTableRow(this)" aria-label="Edit">✎</button>
                                <button class="table-delete-btn" onclick="deleteTableRow(this)" aria-label="Delete">✕</button>
                            </td>
                        </tr>
                        <tr class="table-work-group" draggable="true">
                            <td>
                                <div class="work-name-editable" contenteditable="true">Демонтаж</div>
                            </td>
                            <td>
                                <select class="unit">
                                    <option>м²</option>
                                    <option selected>м³</option>
                                    <option>м.п.</option>
                                    <option>шт.</option>
                                    <option>час</option>
                                </select>
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" step="0.01" class="quantity" value="100">
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" step="0.01" class="price" value="150">
                                <span class="print-value"></span>
                            </td>
                            <td>
                                <input type="number" min="0" max="100" step="1" class="discount" value="0">
                                <span class="print-value"></span>
                            </td>
                            <td class="sum">15000.00</td>
                            <td class="table-actions">
                                <button class="table-move-btn" onclick="moveTableRowUp(this)" aria-label="Move up">↑</button>
                                <button class="table-move-btn" onclick="moveTableRowDown(this)" aria-label="Move down">↓</button>
                                <button class="table-edit-btn" onclick="editTableRow(this)" aria-label="Edit">✎</button>
                                <button class="table-delete-btn" onclick="deleteTableRow(this)" aria-label="Delete">✕</button>
                            </td>
                        </tr>
                    </tbody>
                    <tfoot>
                        <tr class="total-row">
                            <td colspan="5" style="text-align: right;">ИТОГО:</td>
                            <td id="total-sum">15000.00</td>
                            <td></td>
                        </tr>
                    </tfoot>
                </table>
                <div style="margin-top: 10px;">
                    <button class="add-btn" id="add-work-group">Добавить группу работ</button>
                    <button class="add-btn" id="add-sub-work">Добавить подраздел</button>
                </div>
            </div>
        </div>

        <div class="actions">
            <button id="save-btn">Сохранить</button>
            <button id="print-btn">Печать</button>
            <button id="export-btn">Экспорт в Excel</button>
            <button id="clear-btn">Очистить</button>
        </div>
    </div>

    <script>
        (function() {
            // Utility functions
            function sanitizeText(text) {
                return text.replace(/<[^>]*>/g, '').trim();
            }

            function toggleSection(event, section) {
                event.preventDefault();
                const content = document.getElementById(`${section}-content`);
                const button = event.currentTarget.querySelector('.toggle-section');
                const icon = button.querySelector('.section-toggle-icon');
                
                if (content.classList.contains('hidden')) {
                    content.classList.remove('hidden');
                    icon.classList.remove('collapsed');
                    button.innerHTML = '<span class="section-toggle-icon">▼</span> Скрыть';
                } else {
                    content.classList.add('hidden');
                    icon.classList.add('collapsed');
                    button.innerHTML = '<span class="section-toggle-icon">▼</span> Показать';
                }
            }

            function moveWorkUp(button) {
                const workItem = button.closest('.work-item');
                const prevItem = workItem.previousElementSibling;
                if (prevItem) {
                    workItem.parentNode.insertBefore(workItem, prevItem);
                }
            }

            function moveWorkDown(button) {
                const workItem = button.closest('.work-item');
                const nextItem = workItem.nextElementSibling;
                if (nextItem) {
                    workItem.parentNode.insertBefore(nextItem, workItem);
                }
            }

            function startEditing(button) {
                const workItem = button.closest('.work-item');
                const editable = workItem.querySelector('.editable');
                editable.focus();
                const range = document.createRange();
                range.selectNodeContents(editable);
                range.collapse(false);
                const selection = window.getSelection();
                selection.removeAllRanges();
                selection.addRange(range);
            }

            function deleteWork(button) {
                const workItem = button.closest('.work-item');
                if (confirm('Удалить эту работу из перечня?')) {
                    workItem.remove();
                }
            }

            function moveTableRowUp(button) {
                const row = button.closest('tr');
                const prevRow = row.previousElementSibling;
                if (prevRow && !prevRow.classList.contains('total-row')) {
                    row.parentNode.insertBefore(row, prevRow);
                    calculateTotal();
                }
            }

            function moveTableRowDown(button) {
                const row = button.closest('tr');
                const nextRow = row.nextElementSibling;
                if (nextRow && !nextRow.classList.contains('total-row')) {
                    row.parentNode.insertBefore(nextRow, row);
                    calculateTotal();
                }
            }

            function editTableRow(button) {
                const row = button.closest('tr');
                const editable = row.querySelector('.work-name-editable') || row.querySelector('.editable-cell');
                if (editable) {
                    editable.focus();
                    const range = document.createRange();
                    range.selectNodeContents(editable);
                    range.collapse(false);
                    const selection = window.getSelection();
                    selection.removeAllRanges();
                    selection.addRange(range);
                }
            }

            function deleteTableRow(button) {
                const row = button.closest('tr');
                if (confirm('Удалить эту строку из таблицы?')) {
                    row.remove();
                    calculateTotal();
                }
            }

            // Main script
            document.addEventListener('DOMContentLoaded', function() {
                const table = document.getElementById('works-table');
                const tbody = table.querySelector('tbody');
                const addWorkGroupBtn = document.getElementById('add-work-group');
                const addSubWorkBtn = document.getElementById('add-sub-work');
                const totalSumElement = document.getElementById('total-sum');
                const logoUploadBtn = document.getElementById('logo-upload-btn');
                const logoUploadInput = document.getElementById('logo-upload-input');
                const logoImage = document.getElementById('logo-image');
                const logoText = document.getElementById('logo-text');
                const logoTitle = document.getElementById('logo-title');
                const fileName = document.getElementById('file-name');
                const workList = document.getElementById('work-list');
                const addNewWorkBtn = document.getElementById('add-new-work');
                const newWorkName = document.getElementById('new-work-name');
                const newWorkDescription = document.getElementById('new-work-description');
                const documentDate = document.getElementById('document-date');
                const clientName = document.getElementById('client-name');
                const cityInput = document.getElementById('city-input');
                const printBtn = document.getElementById('print-btn');

                // Set default date
                const today = new Date().toISOString().substr(0, 10);
                documentDate.value = documentDate.value || today;

                // Capitalize client name
                clientName.addEventListener('blur', function() {
                    this.value = this.value.split(/\s+/).map(word => 
                        word ? word[0].toUpperCase() + word.slice(1).toLowerCase() : ''
                    ).join(' ');
                });

                // Logo upload
                logoUploadBtn.addEventListener('click', function() {
                    logoUploadInput.click();
                });

                logoUploadInput.addEventListener('change', function() {
                    if (this.files && this.files[0]) {
                        const reader = new FileReader();
                        reader.onload = function(e) {
                            logoImage.src = e.target.result;
                            logoImage.style.display = 'block';
                            logoText.style.display = 'none';
                        };
                        reader.readAsDataURL(this.files[0]);
                        fileName.textContent = this.files[0].name;
                    }
                });

                // Add new work to list
                addNewWorkBtn.addEventListener('click', function() {
                    const workName = sanitizeText(newWorkName.value);
                    const workDescription = sanitizeText(newWorkDescription.value);
                    
                    if (workName) {
                        const workItem = document.createElement('div');
                        workItem.className = 'work-item';
                        workItem.dataset.id = Date.now();
                        workItem.draggable = true;
                        workItem.innerHTML = `
                            <div class="work-content">
                                <div class="editable" contenteditable="true">${workName}</div>
                                <div class="work-description">${workDescription || 'Описание отсутствует'}</div>
                            </div>
                            <div class="work-actions">
                                <button class="move-btn" onclick="moveWorkUp(this)" aria-label="Move up">↑</button>
                                <button class="move-btn" onclick="moveWorkDown(this)" aria-label="Move down">↓</button>
                                <button class="edit-work-btn" onclick="startEditing(this)" aria-label="Edit">✎</button>
                                <button class="delete-work-btn" onclick="deleteWork(this)" aria-label="Delete">✕</button>
                            </div>
                        `;
                        workList.appendChild(workItem);
                        addDragAndDropListenersToWorkItem(workItem);
                        newWorkName.value = '';
                        newWorkDescription.value = '';
                    }
                });

                // Drag and drop for work list
                function addDragAndDropListenersToWorkItem(item) {
                    item.addEventListener('dragstart', function(e) {
                        e.dataTransfer.setData('text/plain', '');
                        this.classList.add('dragging');
                    });
                    item.addEventListener('dragend', function() {
                        this.classList.remove('dragging');
                    });
                }

                workList.addEventListener('dragover', function(e) {
                    e.preventDefault();
                    const dragging = document.querySelector('.dragging');
                    const afterElement = getDragAfterElement(workList, e.clientY);
                    if (afterElement == null) {
                        workList.appendChild(dragging);
                    } else {
                        workList.insertBefore(dragging, afterElement);
                    }
                });

                function getDragAfterElement(container, y) {
                    const draggableElements = [...container.querySelectorAll('.work-item:not(.dragging)')];
                    return draggableElements.reduce((closest, child) => {
                        const box = child.getBoundingClientRect();
                        const offset = y - box.top - box.height / 2;
                        if (offset < 0 && offset > closest.offset) {
                            return { offset: offset, element: child };
                        } else {
                            return closest;
                        }
                    }, { offset: Number.NEGATIVE_INFINITY }).element;
                }

                // Initialize drag for existing work items
                workList.querySelectorAll('.work-item').forEach(addDragAndDropListenersToWorkItem);

                // Drag and drop for table rows
                function addDragAndDropListenersToTableRow(row) {
                    row.addEventListener('dragstart', function(e) {
                        e.dataTransfer.setData('text/plain', '');
                        this.classList.add('dragging');
                    });
                    row.addEventListener('dragend', function() {
                        this.classList.remove('dragging');
                    });
                }

                tbody.addEventListener('dragover', function(e) {
                    e.preventDefault();
                    const dragging = tbody.querySelector('.dragging');
                    const afterElement = getDragAfterElement(tbody, e.clientY);
                    if (afterElement == null || afterElement.classList.contains('total-row')) {
                        tbody.insertBefore(dragging, tbody.querySelector('.total-row'));
                    } else {
                        tbody.insertBefore(dragging, afterElement);
                    }
                    calculateTotal();
                });

                // Initialize drag for existing table rows
                tbody.querySelectorAll('tr:not(.total-row)').forEach(row => {
                    row.draggable = true;
                    addDragAndDropListenersToTableRow(row);
                });

                // Add work group to table
                addWorkGroupBtn.addEventListener('click', function() {
                    const newRow = createTableRow('group');
                    tbody.appendChild(newRow);
                    newRow.draggable = true;
                    addDragAndDropListenersToTableRow(newRow);
                });

                // Add sub work to table
                addSubWorkBtn.addEventListener('click', function() {
                    const workGroups = [...tbody.querySelectorAll('.table-work-group')];
                    if (workGroups.length === 0) {
                        alert('Сначала добавьте группу работ!');
                        return;
                    }
                    
                    const lastGroup = workGroups[workGroups.length - 1];
                    let insertPoint = lastGroup.nextSibling;
                    while (insertPoint && insertPoint.classList.contains('table-sub-work')) {
                        insertPoint = insertPoint.nextSibling;
                    }
                    
                    const newRow = createTableRow('sub');
                    tbody.insertBefore(newRow, insertPoint);
                    newRow.draggable = true;
                    addDragAndDropListenersToTableRow(newRow);
                });

                function createTableRow(type) {
                    const isGroup = type === 'group';
                    const row = document.createElement('tr');
                    row.className = isGroup ? 'table-work-group' : 'table-sub-work';
                    
                    const nameCell = document.createElement('td');
                    const nameDiv = document.createElement('div');
                    nameDiv.className = isGroup ? 'work-name-editable' : 'editable-cell';
                    nameDiv.contentEditable = true;
                    nameDiv.textContent = isGroup ? 'Новая группа работ' : 'Новый подраздел';
                    nameCell.appendChild(nameDiv);
                    row.appendChild(nameCell);
                    
                    if (isGroup) {
                        row.innerHTML += '<td></td><td></td><td></td><td></td><td></td>';
                    } else {
                        const unitCell = document.createElement('td');
                        const select = document.createElement('select');
                        select.className = 'unit';
                        select.innerHTML = `
                            <option>м²</option>
                            <option>м³</option>
                            <option>м.п.</option>
                            <option>шт.</option>
                            <option>час</option>
                        `;
                        const unitPrint = document.createElement('span');
                        unitPrint.className = 'print-value';
                        unitCell.append(select, unitPrint);
                        row.appendChild(unitCell);
                        
                        const qtyCell = document.createElement('td');
                        const qtyInput = document.createElement('input');
                        qtyInput.type = 'number';
                        qtyInput.min = '0';
                        qtyInput.step = '0.01';
                        qtyInput.className = 'quantity';
                        qtyInput.value = '0';
                        const qtyPrint = document.createElement('span');
                        qtyPrint.className = 'print-value';
                        qtyCell.append(qtyInput, qtyPrint);
                        row.appendChild(qtyCell);
                        
                        const priceCell = document.createElement('td');
                        const priceInput = document.createElement('input');
                        priceInput.type = 'number';
                        priceInput.min = '0';
                        priceInput.step = '0.01';
                        priceInput.className = 'price';
                        priceInput.value = '0';
                        const pricePrint = document.createElement('span');
                        pricePrint.className = 'print-value';
                        priceCell.append(priceInput, pricePrint);
                        row.appendChild(priceCell);
                        
                        const discCell = document.createElement('td');
                        const discInput = document.createElement('input');
                        discInput.type = 'number';
                        discInput.min = '0';
                        discInput.max = '100';
                        discInput.step = '1';
                        discInput.className = 'discount';
                        discInput.value = '0';
                        const discPrint = document.createElement('span');
                        discPrint.className = 'print-value';
                        discCell.append(discInput, discPrint);
                        row.appendChild(discCell);
                        
                        const sumCell = document.createElement('td');
                        sumCell.className = 'sum';
                        sumCell.textContent = '0.00';
                        row.appendChild(sumCell);
                        
                        addInputHandlers(row);
                    }
                    
                    const actionsCell = document.createElement('td');
                    actionsCell.className = 'table-actions';
                    actionsCell.innerHTML = `
                        <button class="table-move-btn" onclick="moveTableRowUp(this)" aria-label="Move up">↑</button>
                        <button class="table-move-btn" onclick="moveTableRowDown(this)" aria-label="Move down">↓</button>
                        <button class="table-edit-btn" onclick="editTableRow(this)" aria-label="Edit">✎</button>
                        <button class="table-delete-btn" onclick="deleteTableRow(this)" aria-label="Delete">✕</button>
                    `;
                    row.appendChild(actionsCell);
                    
                    return row;
                }

                // Input handlers with debounce
                function debounce(func, delay) {
                    let timeout;
                    return function(...args) {
                        clearTimeout(timeout);
                        timeout = setTimeout(() => func.apply(this, args), delay);
                    };
                }

                function addInputHandlers(row) {
                    const quantityInput = row.querySelector('.quantity');
                    const priceInput = row.querySelector('.price');
                    const discountInput = row.querySelector('.discount');
                    const unitSelect = row.querySelector('.unit');
                    const sumCell = row.querySelector('.sum');
                    const qtyPrint = row.querySelector('.quantity ~ .print-value');
                    const pricePrint = row.querySelector('.price ~ .print-value');
                    const discPrint = row.querySelector('.discount ~ .print-value');
                    const unitPrint = row.querySelector('.unit ~ .print-value');

                    const calculateSum = debounce(function() {
                        let quantity = parseFloat(quantityInput.value) || 0;
                        let price = parseFloat(priceInput.value) || 0;
                        let discount = parseFloat(discountInput.value) || 0;

                        // Validate
                        if (quantity < 0) quantity = 0;
                        if (price < 0) price = 0;
                        if (discount < 0) discount = 0;
                        if (discount > 100) discount = 100;

                        quantityInput.value = quantity;
                        priceInput.value = price;
                        discountInput.value = discount;

                        const sum = quantity * price * (1 - discount / 100);
                        sumCell.textContent = sum.toFixed(2);

                        // Update print values
                        qtyPrint.textContent = quantity.toFixed(2);
                        pricePrint.textContent = price.toFixed(2);
                        discPrint.textContent = discount.toFixed(0) + '%';
                        unitPrint.textContent = unitSelect.value;

                        calculateTotal();
                    }, 300);

                    quantityInput.addEventListener('input', calculateSum);
                    priceInput.addEventListener('input', calculateSum);
                    discountInput.addEventListener('input', calculateSum);
                    unitSelect.addEventListener('change', calculateSum);

                    // Initial calculation
                    calculateSum();
                }

                // Initialize existing rows
                tbody.querySelectorAll('tr.table-sub-work').forEach(addInputHandlers);
                tbody.querySelectorAll('tr.table-work-group').forEach(row => {
                    if (row.querySelector('.quantity')) {
                        addInputHandlers(row);
                    }
                });

                // Calculate total
                function calculateTotal() {
                    let total = 0;
                    tbody.querySelectorAll('.sum').forEach(cell => {
                        total += parseFloat(cell.textContent) || 0;
                    });
                    totalSumElement.textContent = total.toFixed(2);
                }

                // Save data
                document.getElementById('save-btn').addEventListener('click', function() {
                    const data = {
                        contractor: {
                            name: sanitizeText(document.getElementById('contractor-name').value),
                            phone: sanitizeText(document.getElementById('contractor-phone').value),
                            attachName: document.getElementById('attach-contractor-name').checked,
                            attachPhone: document.getElementById('attach-contractor-phone').checked
                        },
                        client: {
                            name: sanitizeText(document.getElementById('client-name').value),
                            phone: sanitizeText(document.getElementById('client-phone').value),
                            address: sanitizeText(document.getElementById('object-address').value),
                            attachName: document.getElementById('attach-client-name').checked,
                            attachPhone: document.getElementById('attach-client-phone').checked,
                            attachAddress: document.getElementById('attach-object-address').checked
                        },
                        works: [],
                        total: parseFloat(totalSumElement.textContent) || 0,
                        logo: logoImage.style.display !== 'none' ? logoImage.src : null,
                        city: sanitizeText(cityInput.value),
                        logoTitle: sanitizeText(logoTitle.textContent),
                        date: documentDate.value
                    };

                    tbody.querySelectorAll('tr').forEach(row => {
                        if (row.classList.contains('total-row')) return;
                        
                        const name = sanitizeText((row.querySelector('.work-name-editable') || row.querySelector('.editable-cell')).textContent);
                        if (name) {
                            data.works.push({
                                name,
                                unit: row.querySelector('select')?.value || '',
                                quantity: parseFloat(row.querySelector('.quantity')?.value || 0),
                                price: parseFloat(row.querySelector('.price')?.value || 0),
                                discount: parseFloat(row.querySelector('.discount')?.value || 0),
                                sum: parseFloat(row.querySelector('.sum')?.textContent || 0),
                                type: row.classList.contains('table-work-group') ? 'group' : 'sub'
                            });
                        }
                    });

                    try {
                        localStorage.setItem('constructionEstimate', JSON.stringify(data));
                        alert('Данные сохранены!');
                    } catch (e) {
                        alert('Ошибка сохранения: ' + e.message);
                    }
                });

                // Load saved data
                function loadSavedData() {
                    try {
                        const savedData = localStorage.getItem('constructionEstimate');
                        if (!savedData) return;

                        const data = JSON.parse(savedData);

                        document.getElementById('contractor-name').value = data.contractor.name || '';
                        document.getElementById('contractor-phone').value = data.contractor.phone || '';
                        document.getElementById('attach-contractor-name').checked = data.contractor.attachName;
                        document.getElementById('attach-contractor-phone').checked = data.contractor.attachPhone;

                        document.getElementById('client-name').value = data.client.name || '';
                        document.getElementById('client-phone').value = data.client.phone || '';
                        document.getElementById('object-address').value = data.client.address || '';
                        document.getElementById('attach-client-name').checked = data.client.attachName;
                        document.getElementById('attach-client-phone').checked = data.client.attachPhone;
                        document.getElementById('attach-object-address').checked = data.client.attachAddress;

                        if (data.logo) {
                            logoImage.src = data.logo;
                            logoImage.style.display = 'block';
                            logoText.style.display = 'none';
                        }

                        cityInput.value = data.city || 'г. Москва';
                        logoTitle.textContent = data.logoTitle || 'название логотипа';
                        documentDate.value = data.date || today;

                        if (data.works?.length > 0) {
                            tbody.innerHTML = '';
                            data.works.forEach(work => {
                                const row = createTableRow(work.type);
                                const nameDiv = row.querySelector('.work-name-editable') || row.querySelector('.editable-cell');
                                nameDiv.textContent = work.name;

                                if (!row.classList.contains('table-work-group')) {
                                    const select = row.querySelector('select');
                                    select.value = work.unit || 'м²';
                                    row.querySelector('.quantity').value = work.quantity;
                                    row.querySelector('.price').value = work.price;
                                    row.querySelector('.discount').value = work.discount;
                                    row.querySelector('.sum').textContent = work.sum.toFixed(2);
                                }

                                tbody.appendChild(row);
                                row.draggable = true;
                                addDragAndDropListenersToTableRow(row);
                            });
                        }

                        calculateTotal();
                    } catch (e) {
                        console.error('Ошибка загрузки данных:', e);
                    }
                }

                loadSavedData();

                // Print
                printBtn.addEventListener('click', function() {
                    // Update all print values before print
                    tbody.querySelectorAll('tr').forEach(row => {
                        if (row.querySelector('.unit')) {
                            row.querySelector('.unit ~ .print-value').textContent = row.querySelector('.unit').value;
                            row.querySelector('.quantity ~ .print-value').textContent = row.querySelector('.quantity').value;
                            row.querySelector('.price ~ .print-value').textContent = row.querySelector('.price').value;
                            row.querySelector('.discount ~ .print-value').textContent = row.querySelector('.discount').value + '%';
                        }
                    });
                    window.print();
                });

                // Clear
                document.getElementById('clear-btn').addEventListener('click', function() {
                    if (confirm('Очистить все данные?')) {
                        localStorage.removeItem('constructionEstimate');
                        location.reload();
                    }
                });

                // Export to Excel (simple CSV for now)
                document.getElementById('export-btn').addEventListener('click', function() {
                    let csv = 'Перечень работ,Ед. измерения,Объем,Цена,Скидка %,Сумма\n';
                    tbody.querySelectorAll('tr:not(.total-row)').forEach(row => {
                        const cells = row.querySelectorAll('td');
                        csv += Array.from(cells).slice(0,6).map(cell => {
                            let text = cell.querySelector('.work-name-editable, .editable-cell')?.textContent ||
                                       cell.querySelector('select')?.value ||
                                       cell.querySelector('input')?.value ||
                                       cell.querySelector('.sum')?.textContent || '';
                            return `"${text.replace(/"/g, '""')}"`;
                        }).join(',');
                        csv += '\n';
                    });
                    csv += `,,,,ИТОГО,${totalSumElement.textContent}\n';

                    const blob = new Blob([csv], {type: 'text/csv;charset=utf-8;'});
                    const link = document.createElement('a');
                    link.href = URL.createObjectURL(blob);
                    link.download = 'smeta.csv';
                    link.click();
                });

                // Initial total
                calculateTotal();
            });
        })();
    </script>
</body>
</html>

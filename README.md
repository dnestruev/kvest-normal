import time

def print_slow(text):
    for char in text:
        print(char, end='', flush=True)
        time.sleep(0.03)
    print()

def intro():
    print_slow("Вы очнулись посреди заброшенного леса.")
    print_slow("Ваше сердце учащенно бьётся, память туманится...")
    print_slow("Где-то впереди слышатся странные звуки... Что-то зовет вас вперёд!")
    input("\nНажмите Enter, чтобы продолжить...\n")

def forest_path():
    while True:
        choice = input("""
Перед вами два пути:
1. Пойти направо, вдоль ручья.
2. Пойти прямо, сквозь густые заросли.
Ваш выбор: """)
        
        if choice == '1':
            return 'river'
        elif choice == '2':
            return 'bushes'
        else:
            print_slow("Некорректный ввод. Попробуйте снова.")

def river_path():
    print_slow("Вы идёте вдоль тихого журчащего ручья.")
    print_slow("Вдруг замечаете старую табличку:")
    print_slow("'Осторожно! За мостом ловушка!'")
    
    while True:
        choice = input("""
Что будете делать?
1. Перейти реку вброд.
2. Использовать мост.
Ваш выбор: """)
        
        if choice == '1':
            print_slow("Вы успешно переходите реку и продолжаете путь.")
            return 'temple'
        elif choice == '2':
            print_slow("Вы попадаете в ловушку! Ваш приключение закончено.")
            exit_game()
        else:
            print_slow("Некорректный ввод. Попробуйте снова.")

def bush_path():
    print_slow("Вы продираетесь сквозь густые заросли.")
    print_slow("Почва становится мягкой, и внезапно земля уходит из-под ног!")
    print_slow("Вы проваливаетесь в глубокую пещеру...")
    input("\nНажмите Enter, чтобы осмотреться.\n")
    return 'cave'

def cave_scene():
    print_slow("Темнота окутала вас. Но вдруг луч света пробивается сверху.")
    print_slow("Рядом лежит старый фонарь и ключ.")
    
    while True:
        choice = input("""
Что возьмете?
1. Фонарь.
2. Ключ.
Ваш выбор: """)
        
        if choice == '1':
            print_slow("Фонарь освещает туннель, ведущий дальше.")
            return 'underground_temple'
        elif choice == '2':
            print_slow("Ключ пригодится позже?")
            return 'no_key'
        else:
            print_slow("Некорректный ввод. Попробуйте снова.")

def underground_temple():
    print_slow("Свет фонаря озаряет огромный подземный храм.")
    print_slow("Но дверь закрыта, и рядом надпись:")
    print_slow("'Открой меня лишь истинным сокровищем.'")
    
    while True:
        choice = input("""
У вас есть ключ...
1. Попробовать открыть дверь.
2. Осмотреть помещение ещё раз.
Ваш выбор: """)
        
        if choice == '1':
            print_slow("Дверь открывается медленно и тяжело.")
            print_slow("Вы входите внутрь и видите древний артефакт.")
            game_win()
        elif choice == '2':
            print_slow("Комната пуста, кроме двери и надписи.")
        else:
            print_slow("Некорректный ввод. Попробуйте снова.")

def no_key():
    print_slow("Без ключа вам не пройти далее.")
    print_slow("Вероятно, вы упустили шанс раньше.")
    exit_game()

def temple():
    print_slow("Вы стоите перед величественным храмом.")
    print_slow("Вход охраняют статуи древних воинов.")
    print_slow("Они неподвижны, но кажется, следят за каждым вашим движением.")
    
    while True:
        choice = input("""
Что будете делать?
1. Постучаться в ворота.
2. Обойти храм стороной.
Ваш выбор: """)
        
        if choice == '1':
            print_slow("Статуи оживают и преграждают вам путь.")
            print_slow("Это конец вашего приключения.")
            exit_game()
        elif choice == '2':
            print_slow("Вы находите потайной ход и проникаете внутрь храма.")
            return 'inside_temple'
        else:
            print_slow("Некорректный ввод. Попробуйте снова.")

def inside_temple():
    print_slow("За дверью скрывается огромная комната с загадочным алтарём.")
    print_slow("Возле алтаря лежат три предмета: камень, пергамент и светильник.")
    
    while True:
        choice = input("""
Какой предмет выбрать?
1. Камень.
2. Пергамент.
3. Светильник.
Ваш выбор: """)
        
        if choice == '1' or choice == '2':
            print_slow("Предмет оказался бесполезным.")
            continue
        elif choice == '3':
            print_slow("Светильник осветил комнату и открыл тайну.")
            game_win()
        else:
            print_slow("Некорректный ввод. Попробуйте снова.")

def game_win():
    print_slow("Поздравляем! Вы нашли таинственный артефакт и раскрыли секрет храма.")
    print_slow("Спасибо за участие в игре!")
    exit_game()

def exit_game():
    print_slow("Игра окончена.")
    quit()

# Основная логика игры
if __name__ == "__main__":
    intro()
    path_choice = forest_path()
    
    if path_choice == 'river':
        river_path()
    elif path_choice == 'bushes':
        scene = bush_path()
        if scene == 'cave':
            cave_scene()

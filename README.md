Music Player

Учебный Android-музыкальный плеер на Kotlin. Приложение следует современным рекомендациям Google и построено на трёх ключевых технологиях:

    Room — локальная база данных;

    MediaPlayer — воспроизведение аудио;

    Navigation Component — навигация между экранами.

Общая архитектура

Проект разделён на слои, что упрощает поддержку и тестирование:

    слой данных (data) — хранение и доступ к трекам;

    слой воспроизведения (player) — управление MediaPlayer и фоновым сервисом;

    слой UI (ui) — Activity, ViewModel, адаптеры и экраны.

Точка входа — класс MusicPlayerApp, наследующийся от Application. В onCreate он инициализирует два глобальных синглтона: репозиторий и контроллер воспроизведения.
kotlin

class MusicPlayerApp : Application() {
    lateinit var repository: TrackRepository
    lateinit var playback: PlaybackController

    override fun onCreate() {
        val database = AppDatabase.build(this)
        repository = TrackRepository(this, database.trackDao())
        playback = PlaybackController(this)
    }
}

Слой данных: Room как единственный источник правды

Работа с треками построена вокруг Room, что гарантирует реактивное обновление UI при изменении базы.
Сущность TrackEntity

Описывает один трек в таблице tracks. Поля:

    id;

    title;

    artist;

    filePath — путь к аудиофайлу в приватном хранилище приложения;

    coverPath — обложка;

    isLiked — избранное;

    durationMs;

    dateAdded.

DAO TrackDao

Предоставляет методы для работы с базой. Все запросы на чтение возвращают Flow, что позволяет UI автоматически получать обновления:

    observeAll() — все треки, отсортированные по дате добавления;

    observeLiked() — только избранные;

    observeById(id) — поток для конкретного трека;

    insert, update, setLiked — для записи.

База данных AppDatabase

Синглтон, создаваемый через Room.databaseBuilder. Используется fallbackToDestructiveMigration(dropAllTables = true): при несовпадении версии схемы все таблицы пересоздаются. Это допустимо для учебного проекта, но в продакшене потребовало бы миграций.
Репозиторий TrackRepository

Выступает единственным источником правды для треков. UI никогда не обращается к файлам или DAO напрямую, только через репозиторий. Ключевые функции:

    allTracks(), likedTracks(), track(id) — делегируют вызовы DAO;

    setLike(id, liked) — обновляет статус избранного в IO-корутине;

    importAudio(uri) — импорт аудиофайла.

importAudio(uri) через ContentResolver открывает поток, копирует файл в filesDir/audio, извлекает отображаемое имя, создаёт TrackEntity и вставляет его в базу. Поддерживаются только .mp3 и .wav; остальные расширения приводятся к mp3.
Слой воспроизведения: сервис и контроллер

Воспроизведение вынесено в foreground-сервис, чтобы музыка не прерывалась при повороте экрана или переходе между фрагментами. Взаимодействие с сервисом идёт через PlaybackController.
PlaybackService

Класс наследуется от Service и инкапсулирует всю работу с MediaPlayer. Основные обязанности:

    управление состоянием: хранит MutableStateFlow<PlaybackState>, который эмитит текущую позицию, длительность, статус воспроизведения и возможные ошибки;

    воспроизведение: метод play(track) проверяет существование файла, создаёт MediaPlayer, настраивает setOnPreparedListener (запуск и обновление состояния), setOnCompletionListener (сброс позиции) и setOnErrorListener; подготовка асинхронная через prepareAsync();

    прогресс: Handler с progressRunnable каждые примерно 500 мс обновляет positionMs и durationMs в StateFlow;

    фоновый режим: в onCreate вызывает startForeground с уведомлением, что позволяет сервису работать даже при свёрнутом приложении;

    управление: toggle, pause, resume, stop, seekTo — стандартный набор команд.

PlaybackController

Контроллер лениво привязывается к PlaybackService через bindService и зеркалирует его StateFlow в собственный StateFlow, который собирают ViewModel и фрагменты.

Важная деталь: если команда поступает до установления соединения с сервисом, она ставится в очередь (pendingAction) и выполняется после подключения. Это устраняет гонки условий при старте.
Слой UI: ViewModel и реактивные потоки
MainViewModel

Наследуется от AndroidViewModel и получает доступ к repository и playback через MusicPlayerApp. Предоставляет UI следующие потоки:

    tracks: StateFlow<List<TrackEntity>> — все треки;

    favorites: StateFlow<List<TrackEntity>> — избранное;

    playbackState: StateFlow<PlaybackState> — состояние плеера;

    message: SharedFlow<Int> — одноразовые события, например результат импорта.

Методы play, toggle, pause, resume, seekTo делегируют вызовы контроллеру. Также реализованы функции playAll(), next() и previous(), которые вычисляют следующий или предыдущий трек на основе текущего списка и playbackState.trackId.
Навигация и экраны

Структура пакетов ui (main, favorites, track) указывает на использование Navigation Component с несколькими фрагментами:

    ui/main — главный экран со списком всех треков;

    ui/favorites — экран избранного;

    ui/track — детальный экран трека.

MainActivity, вероятно, содержит NavHostFragment и нижнюю навигацию. TrackListAdapter отвечает за отображение списка. UiExt.kt, скорее всего, содержит вспомогательные функции для форматирования длительности и подобных задач.
Типичный сценарий работы

    Запуск: MusicPlayerApp создаёт базу, репозиторий и контроллер. MainActivity загружает MainViewModel, который подписывается на repository.allTracks().

    Отображение списка: TrackDao.observeAll() возвращает Flow, Room автоматически эмитит список при любом изменении таблицы. UI обновляется реактивно.

    Воспроизведение: пользователь нажимает на трек, MainViewModel.play(track) вызывает PlaybackController.play(track). Если сервис ещё не запущен, контроллер запускает его и ставит команду в очередь. После подключения PlaybackService.play(track) создаёт MediaPlayer, начинает воспроизведение и обновляет StateFlow.

    Обновление UI: PlaybackController собирает StateFlow сервиса и передаёт его в MainViewModel. Экран, подписанный на playbackState, автоматически отражает прогресс, название трека и статус паузы.

    Импорт: пользователь выбирает файл через SAF, MainViewModel.import(uri) вызывает TrackRepository.importAudio(uri), который копирует файл в приватную папку и вставляет запись в Room. Flow из DAO сразу эмитит обновлённый список, и трек появляется в UI.

    Избранное: переключение лайка вызывает TrackRepository.setLike, который обновляет поле isLiked в базе. Поток likedTracks() автоматически обновляет экран избранного.

Итог

Приложение построено по схеме MVVM + Repository + Foreground Service. Это хороший учебный пример для демонстрации:

    реактивной работы с Room через Flow;

    интеграции MediaPlayer в фоновый сервис с сохранением состояния при переконфигурациях;

    организации навигации через Navigation Component;

    обработки импорта файлов через Storage Access Framework.

Единственный компромисс — деструктивная миграция базы, которая приемлема для учебного проекта, но не для продакшена. В остальном код демонстрирует аккуратное разделение ответственности и современные подходы к асинхронности: корутины и StateFlow.

### Общая информация

**Rambafile** - это конфигурационный файл Генерамбы для текущего проекта. Не содержит никакой информации, привязанной к конкретному пользователю, поэтому может находиться под управлением git в общем репозитории проекта.

Базовый Rambafile создается полуавтоматически с использованием команды `generamba setup`.

### Пример Rambafile

```yml
### Headers settings
company: Rambler&Co

### Xcode project settings
project_name: GenerambaSandbox
prefix: RDS
xcodeproj_path: GenerambaSandbox.xcodeproj

### Code generation settings section
# The main project target name
project_target: GenerambaSandbox

# The file path for new modules
project_file_path: GenerambaSandbox/Classes/Modules

# The Xcode group path to new modules
project_group_path: GenerambaSandbox/Classes/Modules

### Tests generation settings section
# The tests target name
test_target: GenerambaSandboxTests

# The file path for new tests
test_file_path: GenerambaSandboxTests/Classes/Modules

# The Xcode group path to new tests
test_group_path: GenerambaSandboxTests/Classes/Modules

### Dependencies settings section
podfile_path: Podfile
cartfile_path: Cartfile

### Templates
templates:
- {name: rviper_controller}
- {name: local_template_name, local: 'absolute/file/path'}
- {name: remote_template_name, git: 'https://github.com/igrekde/remote_template'}
```

### Структура

##### Настройки хедеров

- `company: Rambler&Co` - это значение используется при генерации хедеров для добавляемых в проект файлов.

##### Настройки Xcode

- `project_name: GenerambaSandbox` - название текущего проекта, при генерации Rambafile может быть определено автоматически.
- `prefix: RDS` - префикс, который будет добавляться ко всем генерируемым файлам.
- `xcodeproj_path: GenerambaSandbox.xcodeproj` - относительный путь к *xcodeproj*-файлу проекта.

##### Настройки генерации модулей

- `project_target: GenerambaSandbox` - название таргета, в который будут включены все созданные файлы.
- `project_file_path: GenerambaSandbox/Classes/Modules` - путь в файловой системе до папки, в которой будут создаваться все генерируемые модули.
- `project_group_path: GenerambaSandbox/Classes/Modules` - путь к группе проекта в Xcode, в которой будут создаваться все генерируемые модули.

##### Настройки генерации тестов

- `test_target: GenerambaSandboxTests` - название таргета, в который будут включены все созданные тесты.
- `test_file_path: GenerambaSandboxTests/Classes/Modules` - путь в файловой системе до папки, в которой будут создаваться все генерируемые тесты.
- `test_group_path: GenerambaSandboxTests/Classes/Modules` - путь к группе проекта в Xcode, в которой будут создаваться все генерируемые тесты.

##### Настройки систем управления зависимостями

- `podfile_path: Podfile` - относительный путь до `Podfile` (если используется)
- `cartfile_path: Cartfile` - относительный путь до `Cartfile` (если используется)

##### Настройки используемых шаблонов

- `templates:` - ключ, который содержит перечисление всех шаблонов, используемых в данном проекте.
  - `name: rviper_controller` - название шаблона (если не указано больше ни одного параметра, будет осуществлен поиск шаблона с таким названием в [каталоге](https://github.com/rambler-ios/generamba-catalog)).
  - `git: 'https://github.com/igrekde/remote_template'` - путь до git-репозитория с шаблоном (обязательно экранируется кавычками).
  - `local: 'absolute/file/path'` - полный путь до локальной директории с шаблоном.
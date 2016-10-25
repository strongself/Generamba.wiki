### Warning: this is just a discussion, these features aren't implemented yet!

```ruby
# Секция дефолтных значений основных параметров
# Может, ее удобнее вынести в отдельный файл
company = Rambler&Co
project_name = LiveJournal
xcodeproj_path = LiveJournal.xcodeproj
project_targets = [LiveJournal1, LiveJournal2]
test_target = LiveJournalTests

# В options можно задать любые кастомные флаги и те, что описаны в доках команды gen (https://github.com/rambler-digital-solutions/Generamba/wiki/Available-Commands#module-generation)
desc "Generates a simple VIPER module"
ramba viper_module do
	options[:project_targets] = [LiveJournal3, LiveJournal4] # Задаем таргеты Xcode, в которые нужно добавить файлы
	options[:template_name] = 'rviper_controller' # Указываем название шаблона, который будет использоваться в этом лейне
	check_dependencies # Инициируем проверку версий всех пакетов, указанных в шаблоне с проектом
	gen # Генерируем сам модуль
end

desc "Creates a new Xcode project"
ramba create_project do
	sh("liftoff") # Запускаем консольную утилиту liftoff, которая создает новый проект
	add_pods(["Typhoon", "MagicalRecord"]) # Добавляем определенные пакеты (кастомный экшн, подключаемый как плагин)
	gen('appdelegate_template') # Генерируем по шаблону. В этот раз задаем его не через options, а параметром.
	gen('core_data_stack_template') # Генерируем по шаблону. В этот раз задаем его не через options, а параметром.
end
```
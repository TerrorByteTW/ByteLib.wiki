# Getting Config
ByteLib's configuration module is highly opinionated. Under the hood it uses BoostedYAML. ByteLib registers two config files by default, `config.yml` and `lang/en_US.yml`. ByteLib supports any number of languages the developer creates, but `en_US` is mandatory.

## Creating Configuration Files
Configuration files are flexible, but are required to contain a couple of values at minimum. In your `src/main/resources` folder, create a `config.yml` file and a `lang/en_US.yml` folder/file. ByteLib will automatically create the `config.yml` and `lang/en_US.yml` files. `config.yml` must contain a `language` string value, a `bypass-language-check` boolean value, and a `file-version` number value. **ALL** language files must contain a `language-version` number value.

ByteLib supports users creating their own translation files in order to crowd-source translations. However, in order to _use these_, if the plugin doesn't natively support these translations, `bypass-language-check` must be true. If a user sets this to true, protections against unknown language files will be removed and they may experience unknown behavior.

```yaml
# config.yml
file-version: 1
language: en_US
bypass-language-check: false

# lang/en_US.yml
language-version: 1
```

## Registering custom configuration files
To add custom configuration files alongside the standard plugin config and language files, inject `BytePluginConfig` and call the `register()` method within in. `register()` takes two arguments, the first being the name of the configuration file and the second being a `BoostedYamlPluginConfig.YamlSpec` record. `BoostedYamlPluginConfig.YamlSpec` defines the actual path of the file, the resource path within the plugin, the version key (If the file is versioned), and if it's a required file. Note that the name of the configuration is not necessary the file name/path. This allows for shorter names if you plan on referencing them internally quite a bit. 

Below is an example of how the Honeypot plugin registers its `honeypots.yml` file:

```java
// `plugin` is a `JavaPlugin` injected via the constructor in the lifecycle class.
config.register("honeypots", BoostedYamlPluginConfig.YamlSpec.of(plugin.getDataFolder().toPath().resolve("honeypots.yml"), "honeypots.yml"));
```

Check the JavaDoc to see how you can register non-mandatory config files.

## Accessing configuration files
To access the `config.yml` file, inject `BytePluginConfig` and call the `config()` method on it. To access the language file, inject `BytePluginConfig` and call the `lang()` method on it. 

If you need to a custom config file, you may call either `yaml(String name)` or `require(String name)`. `yaml()` will return either the YamlDocument or null if it's not loaded, while `require()` will throw an exception if the config is not loaded. `yaml()` should be used if the config is optional and may not exist, `require()` should be used if it's necessary for the config to exist for the plugin to function.

A utility method, `locale()`, exists if you wish to obtain the current locale being used.

## Reloading config files
You can reload config files by calling `reload()`, which reloads all config files, or calling `reload(String name)` to reload a specific registered config file.

# Getting Translations
Normally, devs must handle formatting themselves. While ByteLib handles language files automatically, if developers want formatting capabilities, this is a manual process.

ByteLib contains a `MiniMessageTranslator` that can be used to assist with this process. Use of these methods requires injecting `Translator` from ByteLib.

## Lang > Component translation
Call the `tr()` method to automatically handle MiniMessage tags in your lang files. This method takes a key, which is the key of the message in your language file, as well as a list of optional `TagResolver`s. `TagResolver` is an Adventure API type, please reference Adventure API's documentation for info on this.

`tr()` will automatically return the proper message from the currently active language file, handling translating colors and other tags. If your language file contains a `prefix` value, this will be treated as a TagResolver. Any instance of `<prefix>` in your messages will be translated to the value of `prefix` in your language file! 

## Lang > Title translations
A utility method, which is primarily meant for my plugins, is `title()`, which allows you to easily craft titles from your language file. A title is **required** to be formatted as such:
```yaml
# lang/[langFile].yml
titleKey:
  title: Title value
  subtitle: Subtitle value
```

`TagResolver`s can be passed into this method, just like `tr`, and the times can be configured as well.
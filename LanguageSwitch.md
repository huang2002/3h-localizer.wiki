# LanguageSwitch

```ts
/**
 * Type of dictionaries.
 */
type Dict = Record<string | symbol, string>;

/**
 * Type of dictionary names.
 */
type DictName = string | symbol;

/**
 * Type of options for {@link LanguageSwitch}.
 */
interface LanguageSwitchOptions<DictType extends Dict = Dict, DictNameType extends DictName = DictName> {
    dicts: Record<DictNameType, DictType>;
    defaultLanguage: DictNameType;
}

/**
 * Class of language switch managers.
 */
class LanguageSwitch<DictType extends Dict = Dict, DictNameType extends DictName = DictName> {

    /**
     * Constructor of {@link LanguageSwitch}.
     */
    constructor(options: LanguageSwitchOptions<DictType, DictNameType>);

    /**
     * The ref that stores current language.
     * (You can modify the value of this ref
     * to select the dictionary to use.)
     *
     * @example
     * ```vue
     * <select v-model="language">
     *     <!-- options here... -->
     * </select>
     * ```
     */
    readonly language: Ref<DictNameType>;

    /**
     * Current dictionary.
     * (You should define translated texts in `dicts`
     * and use `dict` to access them responsively.)
     *
     * @example
     * ```vue
     * <h1>{{ dict.TITLE }}</h1>
     * <p>{{ dict.DESCRIPTION }}</p>
     * ```
     */
    readonly dict: ComputedRef<DictType>;

    /**
     * Defined dictionaries.
     *
     * @example
     * ```js
     * languageSwitch.dicts = {
     *     'en-US': {
     *         HELLO: 'hello!',
     *     },
     *     'zh-CN': {
     *         HELLO: '你好！',
     *     },
     * };
     * ```
     */
    dicts: Record<DictNameType, DictType>;

    /**
     * Default language to use.
     */
    defaultLanguage: DictNameType;
}
```

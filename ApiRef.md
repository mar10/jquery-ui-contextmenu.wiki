## jquery.ui-contextmenu - API documentation

  * [Options](#options)
  * [Menu Entry Properties](#menu-entry-properties)
  * [Methods](#methods)
  * [Events](#events)


-------


### Options

The context menu is initialized with an options hash like so:

```js
$("#container").contextmenu({
  // Options:
  delegate: ".hasmenu",
  menu: [
    ...
    ],
  // Events:
  beforeOpen: function(event, ui) {
    ...
  },
  select: function(event, ui) {
    alert("select " + ui.cmd + " on " + ui.target.text());
  }
});
```

The following options are available:

<dl>
<dt>addClass</dt>
<dd>
    Type: <code>String</code>,
    default: <code>"ui-contextmenu"</code><br>
    This class is added to the outer ul element.
</dd>
<dt>autoFocus</dt>
<dd>
    Type: <code>Boolean</code>,
    default: <code>false</code><br>
    Set keyboard focus to first menu entry on open.
</dd>
<dt>appendTo</dt>
<dd>
    Type: <code>String | jQuery | Element</code>,
    default: <code>"body"</code><br>
    Parent element for generated <code>&lt;ul></code> markup.
</dd>
<dt>autoTrigger</dt>
<dd>
    Type: <code>Boolean</code>,
    default: <code>true</code><br>
    Set `false` to prevent opening on a browser's `contextmenu` event, which is
    normally triggered by a  mouse rightclick.<br>
    The menu can still be opened by calling the `open()` method.
</dd>
<dt>closeOnWindowBlur</dt>
<dd>
    Type: <code>Boolean</code>,
    default: <code>true</code><br>
    Close menu when window loses focus, e.g. the user click into another frame.
</dd>
<dt>delegate</dt>
<dd>
    Type: <code>String</code>, <b>mandatory</b><br>
    A selector to filter the elements that trigger the context menu.<br>
    Examples:<br>
    <code>".has-menu"</code>, <code>"span.my-element,div.my-container"</code>,
</dd>
<dt>hide</dt>
<dd>
    Type: <code> Boolean | Number | String | Object</code>,
    default: <code>{ effect: "fadeOut", duration: "fast" }</code><br>
    Effect applied when hiding the popup.<br>
    See <a href="http://api.jqueryui.com/jQuery.widget/#option-show">sample</a>
    for possible option values.
</dd>
<dt>ignoreParentSelect</dt>
<dd>
    Type: <code>Boolean</code>, default: <code>true</code><br>
    If <code>true</code>, a click on a menu item that contains a sub-menu, will
    <em>not</em> trigger the <code>select</code> event.
</dd>
<dt>menu</dt>
<dd>
    Type: <code>Object[] | String | jQuery</code><br>
    jQuery object or selector of HTML markup that
    defines the context menu structure (see
    <a href="http://jqueryui.com/menu/">jQueryUI menu</a> for details).<br>
    If an array of objects is passed, it will be used to generate
    such markup on the fly.
</dd>
<dt>position</dt>
<dd>
    Type: <code>Object | Function</code>,<br>
    default: <code>{my: "left top", at: "center", of: event, collision: "fit"}</code><br>
    Define position where popup opens. A simple <a href="http://api.jqueryui.com/position/">position</a> may be passed.<br>
    Also a function may be specified, to recalculate position every time:<br>
    <pre>
    $("#container").contextmenu({
        position: function(event, ui){
            return {my: "left top", at: "left bottom", of: ui.target};
        }, ...</pre>
</dd>
<dt>preventContextMenuForPopup</dt>
<dd>
    Type: <code>Boolean</code>, default: <code>false</code><br>
    Prevent that a right click inside an open popup menu will open the browser's
    system context menu.
</dd>
<dt>preventSelect</dt>
<dd>
    Type: <code>Boolean</code>, default: <code>false</code><br>
    Prevent accidental text selection of potential menu targets on doubleclick
    or drag.<br>
    This option dynamically creates <code>user-select: none</code> CSS rules for the selector that was
    passed as <code>delegate</code> option.
</dd>
<dt>show</dt>
<dd>
    Type: <code> Boolean | Number | String | Object</code>,
    default: <code>{ effect: "slideDown", duration: "fast"}</code><br>
    Effect applied when showing the popup.<br>
    See <a href="http://api.jqueryui.com/jQuery.widget/#option-show">sample</a>
    for possible option values.
</dd>
<dt>taphold</dt>
<dd>
    Type: <code>Boolean</code>, default: <code>false</code><br>
    Open menu on <a href="http://api.jquerymobile.com/taphold/">taphold events</a>,
    which is especially useful for touch devices (but may require external
    plugins to generate <code>taphold</code> events).
</dd>
<dt>uiMenuOptions</dt>
<dd>
    Type: <code>Object</code>, default: <code>{}</code><br>
    Custom options passed to UI Menu, when the widget is created.<br>
    Especially useful to tweak the <a href="http://api.jqueryui.com/menu/#option-position">position of submenus</a>.
</dd>
</dl>


### Menu Entry Properties

Menu entries are defined as a (nested) list of options inside the global `menu`
option:

```js
$("#container").contextmenu({
  delegate: ".hasmenu",
  menu: [
    {title: "Copy", cmd: "copy", uiIcon: "ui-icon-copy"},
    {title: "----"},
    {title: "More", children: [
      {title: "Sub 1", cmd: "sub1"},
      {title: "Sub 2", cmd: "sub1"}
      ]}
    ],
  select: function(event, ui) {
    alert("select " + ui.cmd + " on " + ui.target.text());
  }
});
```

Following a list of available properties per menu entry:

<dl>
<dt>action</dt>
<dd>
    Type: <code>Function</code>, default: n.a.<br>
    Optional callback that will be executed when the entry is selected.<br>
    This is an alternative to implementing the `select` event handler.
</dd>
<dt>addClass</dt>
<dd>
    Type: <code>String</code>, default: <code>""</code><br>
    Additional class name(s) to be added to the entry's &lt;li> element.
    Separate multiple class names with a space.<br>
    Custom CSS may be applied like <code>.ui-menu .my-class { color: red; }</code>.<br>
    (See also <code>setClass</code>.)
</dd>
<dt>cmd</dt>
<dd>
    Type: <code>String</code>, default: <code>""</code><br>
    Optional identifier associated with the menu entry.
    It can later be accessed in the <i>select</i> event as <code>ui.cmd</code>.
</dd>
<dt>data</dt>
<dd>
    Type: <code>Object</code>, default: <code>{}</code><br>
    Optional hash of additional properties that will be added to the entry's
    <i>data</i> attribute.<br>
    It can later be accessed in the <i>select</i> event as <code>ui.item.data()</code>.
</dd>
<dt>disabled</dt>
<dd>
    Type: <code>Boolean | Function</code>, default: <code>false</code><br>
    Pass <i>true</i> to disable the entry.<br>
    If a <code>function(event, ui)</code> is passed, it will be called on every
    menu open. Return values are <i>true</i>, <i>false</i>, or <i>"hide"</i>, so
    it can also be used to temprarily remove entries from the menu.
</dd>
<dt>hide</dt>
<dd>
    Type: <code>Boolean</code>, default: <code>false</code><br>
    Pass <i>true</i> to hide the entry.<br>
    <b>Note:</b> this property is only evaluated by <code>updateEntry()</code>.
</dd>
<dt>isHeader</dt>
<dd>
    Type: <code>Boolean</code>, default: <code>false</code><br>
    The entry will be displayed as a category header, i.e. styled with the
    `.ui-widget-header` class and not selectable.<br>
    NOTE: requires jQuery UI 1.11+
</dd>
<dt>setClass</dt>
<dd>
    Type: <code>String</code>, default: <code>""</code><br>
    This option is only available for <code>updateEntry()</code>.<br>
    Unlike <code>addClass</code>, existing previous custom classes are removed
    before new classes are added.
</dd>
<dt>title</dt>
<dd>
    Type: <code>String | Function</code>, default: <code>""</code><br>
    The displayed name of the menu entry. Use dashes (<code>"---"</code>) to
    define a separator.<br>
    Note that `title` may contain html markup, so <b>make sure to escape external
    strings correctly!</b><br>
    If a <code>function(event, ui)</code> is passed, it will be called on every
    menu open. The returned string or object value will be used with
    <code>setEntry()</code>.
</dd>
<dt>tooltip</dt>
<dd>
    Type: <code>String | Function</code>, optional<br>
    Add a <code>title</code> attribute to the menu markup, which will be displayed
    as tooltip by most browser (or external plugins).
</dd>
<dt>uiIcon</dt>
<dd>
    Type: <code>String</code>, default: ""<br>
    If defined, an icon is added to the menu entry. For example passing
    <code>"ui-icon-copy"</code> will generate this element:
    <code>&lt;span class='ui-icon ui-icon-copy' /></code>.<br>
    See also <<a href="http://api.jqueryui.com/theming/icons/">Icon Overview</a>.
</dd>
</dl>


### Methods

Methods may be called like so: `$(SELECTOR).contextmenu(METHOD, <args>)`

For example:
```js
$(document).contextmenu("enableEntry", "paste", false);
```

Following a list of available methods:

<dl>
<dt>close()</dt>
<dd>
    Close context menu if open.<br>
    Call like <code>$(...).contextmenu("close");</code>.
</dd>
<dt>enableEntry(cmd, flag)</dt>
<dd>
    Enable or disable the entry. `flag` defaults to `true`<br>
    Call like <code>$(...).contextmenu("enableEntry", "paste", false);</code>.
</dd>
<dt>getEntry(cmd)</dt>
<dd>
    Return the jQuery object for the menu entry's <code>&lt;li&gt;</code> element.
    It contains the wrapper and potentially a nested <code>&lt;ul&gt;</code>
    element.
</dd>
<dt>getEntryWrapper(cmd)</dt>
<dd>
    Return the jQuery object for the menu entry's wrapper element that contains
    title and icons.<br>
    For jQuery UI 1.12 this is a <code>&lt;div&gt;</code> tag inside the element's
    <code>&lt;li&gt;</code>, but the markup is different for jQuery UI 1.10 and 1.11.
</dd>
<dt>getMenu()</dt>
<dd>
    Return the jQuery object for the menu's <code>UL</code> element.
</dd>
<dt>isOpen()</dt>
<dd>
    Return true if popup is visible.
</dd>
<dt>open(targetOrEvent[, extraData])</dt>
<dd>
    Open context menu on a specific target.<br>
    `targetOrEvent` may either be a target element (jQuery object) or a mouse event.<br>
    <b>Note:</b> the target object must match the options.delegate filter.<br>
    Call like <code>$(...).contextmenu("open", $(target)[, extraData]);</code>.
    Optional `extraData` will be available in event handlers as <code>ui.extraData</code>.<br>
    See also <a href="https://github.com/mar10/jquery-ui-contextmenu/wiki#howto-trigger-the-menu-on-custom-events">the wiki</a>.
</dd>
<dt>replaceMenu(menu)</dt>
<dd>
    Replace the whole menu definition.<br>
    Call like <code>$(...).contextmenu("replaceMenu", "#menu2");</code>.
    or <code>$(...).contextmenu("replaceMenu", [{title: "aaa"}, {title: "bbb"}, ...]);</code>.
</dd>
<dt>setEntry(cmd, data)</dt>
<dd>
    Redefine menu entry completely.<br>
    Call like <code>$(...).contextmenu("setEntry", "paste", {title: "Paste link", uiIcon: "ui-icon-copy" });</code>.
    <br>
    Note: in version 1.x this method </b>
    <br>
    Note that `title` may contain html markup, so <b>make sure to escape external
    strings correctly!</b>
</dd>
<dt>setIcon(cmd, icon)</dt>
<dd>
    A shortcut for <code>updateEntry(cmd, {uiIcon: icon})</code>.
</dd>
<dt>setTitle(cmd, title)</dt>
<dd>
    A shortcut for <code>updateEntry(cmd, {title: title})</code>.
    <br>
    Note that `title` may contain html markup, so <b>make sure to escape external
    strings correctly!</b>
</dd>
<dt>showEntry(cmd, flag)</dt>
<dd>
    Show or hide the entry. `flag` defaults to `true`<br>
    Call like <code>$(...).contextmenu("showEntry", "paste", false);</code>.
</dd>
<dt>updateEntry(cmd, data)</dt>
<dd>
    Adjust the menu entry's properties.<br>
    Unlike <code>setEntry()</code>, this methode will leave properties untouched
    that are not listed in <code>data</code>.
    Pass `null` values to remove a property.<br>
    Call like <code>$(...).contextmenu("updateEntry", "paste", {title: "Paste 'xxx' to 'yyy'"});</code>.
    <br>
    Note that `title` may contain html markup, so <b>make sure to escape external
    strings correctly!</b>
</dd>
</dl>


### Events

A few new events are triggered by jquery-contextmenu.

In addition, jquery-contextmenu exposes events from original [jQueryUI menu] plugin
(`blur`, `create`, `focus`, `select`).<br>
However, since the `event.target` parameter contains the menu item, we additionally pass the element
that was right-clicked as `ui.target`.

Events may be handled by passing a handler callback option:

```js
$("#container").contextmenu({
    [...]
    select: function(event, ui) {
        alert("select " + ui.cmd + " on " + ui.target.text());
    }
});
```

Alternatively a handler may be bound, so this is equivalent:
```js
$("#container").on("contextmenuselect", function(event, ui) {
    alert("select " + ui.cmd + " on " + ui.target.text());
});
```

Following a list of available events:

<dl>
<dt>beforeOpen(event, ui)</dt>
<dd>
    Triggered just before the popup menu is opened.<br>
    Return <code>false</code> to prevent opening.<br>
    This is also a good place to modify the menu (i.e. hiding, disabling, or
    renaming entries, or replace the menu altogether).
</dd>
<dt>blur(event, ui)</dt>
<dd>
    Triggered when the menu loses focus (original jQuery UI Menu event).
</dd>
<dt>close(event, ui)</dt>
<dd>
    Triggered when the menu is closed.
</dd>
<dt>create(event, ui)</dt>
<dd>
    Triggered when the contextmenu widget is created.
</dd>
<dt>createMenu(event, ui)</dt>
<dd>
    Triggered when the popup menu is created (original jQuery UI Menu `create` event).
</dd>
<dt>focus(event, ui)</dt>
<dd>
    Triggered when a menu gains focus or when any menu item is activated (original jQuery UI Menu event).
</dd>
<dt>open(event, ui)</dt>
<dd>
    Triggered when the menu is opened.
</dd>
<dt>select(event, ui)</dt>
<dd>
    Triggered when a menu item is selected.<br>
    <code>ui.cmd</code> contains the command id.
    Return <code>false</code> to prevent closing the menu.
</dd>
</dl>


[jQueryUI menu]: http://jqueryui.com/menu/

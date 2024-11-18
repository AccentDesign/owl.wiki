```html
@tabsLoadHandle.Once() {
    <script type="text/javascript">
        const cache = {
            data: {},
            add: function(key, value) { this.data[key] = value; },
            get: function(key) { return this.data[key]; },
            has: function(key) { return this.data.hasOwnProperty(key); },
        };

        function owlTabBeforeRequest(event) {
            console.log(event);
            const tabs = event.target.closest(".owl-tabs");
            const current = tabs.querySelector("[aria-selected=true]");
            const content = tabs.querySelector(".owl-tabs-content");

            // set the current tab content in the cache before we proceed
            cache.add(current.dataset.tab, content.innerHTML);

            // if there is tab content already seen, use it and cancel the load
            if (cache.has(event.target.dataset.tab)) {
                content.innerHTML = cache.get(event.target.dataset.tab)
                current.setAttribute("aria-selected", "false");
                event.target.setAttribute("aria-selected", "true");
                event.returnValue = false;
                htmx.process(content);
            }
        }

        function owlTabAfterOnLoad(event) {
            console.log(event);
            const tabs = event.target.closest(".owl-tabs");
            const current = tabs.querySelector("[aria-selected=true]");
            current.setAttribute("aria-selected", "false");
            event.target.setAttribute("aria-selected", "true");
        }
    </script>
}
```
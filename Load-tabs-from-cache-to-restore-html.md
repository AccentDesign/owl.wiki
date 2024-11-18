```go
package examples

var tabsLoadHandle = templ.NewOnceHandle()

var tabsStyles = []string{"typography.css", "tab.css"}

func tab(name, url string, selected bool) templ.Attributes {
	return templ.Attributes{
	    "data-tab":                     name,
		"class":                        "owl-tabs-trigger",
		"role":                         "tab",
		"aria-selected":                templ.KeyValue[string, bool]{Key: "true", Value: selected},
		"hx-get":                       string(templ.URL(url)),
		"hx-target":                    ".owl-tabs-content",
		"hx-swap":                      "outerHTML",
		"hx-on:htmx:before-request":    "owlTabBeforeRequest(event)",
        "hx-on:htmx:after-request":     "owlTabAfterRequest(event)",
	}
}

templ Tabs() {
	@Base(tabsStyles) {
		<h1 class="owl-h1 mb-10">tabs</h1>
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

                function owlTabAfterRequest(event) {
			         console.log(event);
                     const tabs = event.target.closest(".owl-tabs");
                     const current = tabs.querySelector("[aria-selected=true]");
                     current.setAttribute("aria-selected", "false");
                     event.target.setAttribute("aria-selected", "true");
                }
            </script>
		}
		<div class="w-[400px]">
			<div class="owl-tabs">
				<div class="owl-tabs-list" role="tabslist">
					<button { tab("tab-account", "tabs-account.html", true)... }>Account</button>
					<button { tab("tab-password", "tabs-password.html", false)... }>Password</button>
				</div>
				@TabContentAccount()
			</div>
			<p class="owl-p">HTMX is used to load and swap out the tabs content</p>
		</div>
	}
}

templ TabContentAccount() {
	<div class="owl-tabs-content p-4 rounded border shadow">
		<p class="owl-h4">Account</p>
		<p class="owl-p">Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
	</div>
}

templ TabContentPassword() {
	<div class="owl-tabs-content p-4 rounded border shadow">
		<p class="owl-h4">Password</p>
		<p class="owl-p">Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.</p>
	</div>
}

```
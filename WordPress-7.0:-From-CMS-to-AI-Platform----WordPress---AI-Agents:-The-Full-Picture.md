# WordPress Just Became an AI Operating System - Here's What Changed

(In my opinion, we can call it Text and Create instead of Drag and drop builder now).

WordPress 7.0 ships with something no one expected: **built-in AI infrastructure**. Not a chatbot. Not a writing assistant. A foundational layer that turns every WordPress site into a platform that AI agents can discover, understand, and operate.

This is the biggest architectural shift since the REST API landed in WordPress 4.7.

Let's break it down.

---

## The Problem With AI in WordPress Today

Right now, every AI plugin is an island.

You install an SEO plugin with AI features - it asks for your OpenAI key. You install a content generation plugin - it asks for the same key again. You install an image alt-text generator - same story. Five AI plugins, five separate settings pages, five copies of the same API key, five different wrappers doing the same thing.

```
Plugin A → its own OpenAI wrapper → OpenAI
Plugin B → its own OpenAI wrapper → OpenAI
Plugin C → its own Anthropic wrapper → Anthropic
Plugin D → its own Google wrapper → Google
```

Every plugin reinvents the wheel. No plugin knows what any other plugin can do. And no AI agent outside the browser - like Claude Desktop or VS Code Copilot - can interact with any of it.

---

## What WordPress 7.0 Introduces

Three building blocks that change everything:

```
1. WP AI Client     → One shared AI function for all plugins
2. Abilities API    → A public registry of what plugins can do
3. MCP Adapter      → A bridge that connects AI agents to your site
```

Together, they turn WordPress from a system that humans operate through a browser into a system that **AI agents can operate programmatically**.

---

## Building Block 1: WP AI Client

### The Shared Phone Line

Instead of every plugin building its own AI connection, WordPress now ships **one function** that any plugin can call:

```php
$text = wp_ai_client_prompt( 'Write a product description for wireless headphones.' )
    ->generate_text();
```

That's it. One line. Your plugin doesn't know or care whether the site uses Claude, GPT, or Gemini. It just works with whatever the site admin has configured.

### How API Keys Work (This Is the Key Insight)

Your plugin does **not** need its own settings page for AI credentials. Here's how it flows:

**Step 1** - The site admin installs a provider plugin from WordPress.org:
- AI Provider for Anthropic (Claude)
- AI Provider for Google (Gemini)
- AI Provider for OpenAI (GPT)
- Community options: Ollama, Grok, OpenRouter

**Step 2** - The site admin sets the API key once, in `wp-config.php`:
```php
define( 'ANTHROPIC_API_KEY', 'sk-ant-xxx' );
```

**Step 3** - Every plugin on the site can now make AI calls. No key management. No encryption. No settings page. The provider handles it.

```
Before:  Each plugin → its own key management → its own API wrapper → provider
After:   Each plugin → wp_ai_client_prompt() → WordPress core → provider plugin → provider
```

Think of it like `$wpdb`. WordPress ships the database abstraction - you configure MySQL once, and every plugin uses `$wpdb` to talk to it. Now the same pattern exists for AI.

### What You Can Do With It

**Simple text generation:**
```php
$text = wp_ai_client_prompt( 'Write a haiku about WordPress.' )
    ->generate_text();
```

**With system instructions and model preferences:**
```php
$summary = wp_ai_client_prompt( 'Summarize this article: ' . $content )
    ->using_system_instruction( 'Write concise, factual summaries. Two sentences max.' )
    ->using_temperature( 0.2 )
    ->using_model_preference( 'claude-sonnet-4-6', 'gpt-5.1', 'gemini-3-pro' )
    ->generate_text();
```

The `using_model_preference()` method says: *"I prefer Claude, but GPT or Gemini work too."* If none of these are configured on the site, it falls back to whatever is available.

**Structured JSON output:**
```php
$json = wp_ai_client_prompt( 'Extract 5 keywords from: ' . $text )
    ->as_json_response( [
        'type'  => 'array',
        'items' => [ 'type' => 'string' ],
    ] )
    ->generate_text();

$keywords = json_decode( $json, true );
// ['WordPress', 'performance', 'caching', 'plugins', 'optimization']
```

**Image analysis (multimodal):**
```php
$alt_text = wp_ai_client_prompt( 'Generate alt text for this image.' )
    ->using_system_instruction( 'Under 125 characters. Describe objectively. No "Image of" prefix.' )
    ->with_file( get_attached_file( $id ), get_post_mime_type( $id ) )
    ->generate_text();
```

**Image generation:**
```php
$image = wp_ai_client_prompt( 'A minimalist WordPress logo in watercolor style' )
    ->generate_image();

echo '<img src="' . esc_url( $image->getDataUri() ) . '">';
```

**Feature detection (should you show the AI button?):**
```php
$prompt = wp_ai_client_prompt( 'test' );

if ( $prompt->is_supported_for_text_generation() ) {
    // Show the AI-powered feature
} else {
    // Show: "Install an AI provider plugin to use this feature"
}
```

This is critical. Your plugin doesn't crash if no provider is configured - it gracefully degrades.

**JavaScript API (admin side):**
```php
// Enqueue the script
add_action( 'admin_enqueue_scripts', function() {
    wp_enqueue_script( 'wp-ai-client' );
} );
```
```javascript
// Same fluent API, camelCase
const text = await wp.aiClient.prompt( 'Write a blog post intro.' )
    .usingSystemInstruction( 'You are a WordPress content expert.' )
    .usingTemperature( 0.7 )
    .generateText();
```

### All Available Methods

| Category | Methods |
|----------|---------|
| **Content** | `with_text()`, `with_file()`, `with_history()`, `with_message_parts()` |
| **Model** | `using_model_preference()`, `using_model()`, `using_provider()` |
| **Parameters** | `using_temperature()`, `using_max_tokens()`, `using_top_p()`, `using_system_instruction()`, `using_stop_sequences()`, `using_frequency_penalty()`, `using_presence_penalty()` |
| **Output** | `as_json_response()`, `as_output_modalities()`, `as_output_mime_type()` |
| **Detection** | `is_supported()`, `is_supported_for_text_generation()`, `is_supported_for_image_generation()` |
| **Generate** | `generate_text()`, `generate_texts()`, `generate_image()`, `generate_images()`, `generate_result()`, `convert_text_to_speech()` |

### Error Handling

Follows standard WordPress patterns:
```php
$text = wp_ai_client_prompt( 'Hello' )->generate_text();

if ( is_wp_error( $text ) ) {
    // API error, no provider configured, rate limit, etc.
    error_log( $text->get_error_message() );
    return;
}

echo wp_kses_post( $text );
```

---

## Building Block 2: Abilities API

### Plugins Announcing What They Can Do

This is the most interesting part of the entire stack.

Right now, when you build a WordPress plugin, your features are **invisible** to the outside world. Another plugin can't discover them. An AI agent can't see them. They're locked inside your code behind menu pages and custom REST routes.

The Abilities API changes this. It's a **public registry** where plugins declare their capabilities in a machine-readable format.

```php
add_action( 'wp_abilities_api_init', function() {
    wp_register_ability( 'seo-tools/generate-meta', [
        'label'       => 'Generate Meta Description',
        'description' => 'Creates an SEO-optimized meta description for any WordPress post.',
        'category'    => 'seo-tools',

        'input_schema' => [
            'type'       => 'object',
            'properties' => [
                'post_id' => [
                    'type'        => 'integer',
                    'description' => 'The ID of the post',
                ],
            ],
            'required' => [ 'post_id' ],
        ],

        'output_schema' => [
            'type'       => 'object',
            'properties' => [
                'meta_description' => [ 'type' => 'string' ],
                'character_count'  => [ 'type' => 'integer' ],
            ],
        ],

        'execute_callback' => function( $input ) {
            $post    = get_post( $input['post_id'] );
            $content = wp_strip_all_tags( $post->post_content );
            // ... your logic here ...
            return [
                'meta_description' => $generated_meta,
                'character_count'  => strlen( $generated_meta ),
            ];
        },

        'permission_callback' => function() {
            return current_user_can( 'edit_posts' );
        },

        'meta' => [
            'show_in_rest' => true,
            'annotations'  => [
                'readonly'    => true,
                'destructive' => false,
                'idempotent'  => true,
            ],
            'mcp' => [ 'public' => true ],
        ],
    ] );
} );
```

### What Happens When You Register an Ability

Three things, **automatically**, with zero extra code:

**1. A REST endpoint is created:**
```
POST /wp-json/wp-abilities/v1/seo-tools/generate-meta/run
Body: { "post_id": 42 }
```
You didn't write a REST controller. You didn't register a route. It just exists.

**2. An MCP tool is created:**
Claude Desktop, VS Code, or any MCP-compatible AI agent can now discover and call this ability.

**3. It becomes available as an AI function call:**
```php
$result = wp_ai_client_prompt( 'Improve the SEO of post #42.' )
    ->using_abilities( 'seo-tools/generate-meta', 'seo-tools/get-score' )
    ->generate_result();
```
The AI model decides *when* to call which ability during the conversation. This is tool use / function calling, built right into WordPress.

### Before You Register Abilities, Register a Category

```php
add_action( 'wp_abilities_api_categories_init', function() {
    wp_register_ability_category( 'seo-tools', [
        'label'       => __( 'SEO Tools', 'my-plugin' ),
        'description' => __( 'Search engine optimization abilities.', 'my-plugin' ),
    ] );
} );
```

### The Naming Convention
Abilities follow the pattern `namespace/ability-name`:
- `seo-tools/generate-meta`
- `woocommerce/get-orders`
- `forms/submit-entry`

Lowercase, hyphens only, single slash separating namespace from name.

### Annotations: Telling AI What's Safe

The `annotations` field in meta is important - it tells AI agents about the nature of the ability:

```php
'annotations' => [
    'readonly'    => true,   // Doesn't change data - safe to call freely
    'destructive' => false,  // Doesn't delete anything
    'idempotent'  => true,   // Calling it twice gives the same result
    'instructions' => 'Use this when the user asks about SEO scores.',
],
```

An AI agent will be more cautious about calling an ability marked `destructive => true`.

### Available PHP Functions

```php
// Register
wp_register_ability( $name, $args );
wp_register_ability_category( $slug, $args );

// Query
wp_get_ability( $name );          // Returns WP_Ability or null
wp_get_abilities();               // Returns all registered abilities
wp_has_ability( $name );          // Boolean

// Execute
$ability = wp_get_ability( 'my-plugin/do-something' );
$result  = $ability->execute( [ 'post_id' => 42 ] );

// Check permissions
$allowed = $ability->check_permissions( $input ); // true, false, or WP_Error
```

---

## Building Block 3: MCP Adapter

### The Bridge to AI Agents

MCP - Model Context Protocol - is an open standard that lets AI assistants connect to external tools and data sources. It was created by Anthropic and adopted by OpenAI, Google, Microsoft, and others.

Without MCP, Claude Desktop is powerful but isolated. It can think, write, analyze - but it can't *do things* on your WordPress site.

With MCP + the WordPress MCP Adapter, your WordPress site becomes a set of tools that any AI agent can use:

```
User types in Claude Desktop:
  "Find all draft posts from last week, pick the best one, and publish it."

Claude:
  1. Calls "get-posts" ability (drafts, last 7 days)
  2. Reads all returned posts
  3. Analyzes quality, picks the best
  4. Calls "publish-post" ability
  5. Reports: "Published 'WordPress 7.0 Guide'."
```

No custom code. No browser. No dashboard. The AI operated the site through registered abilities.

### Setting It Up

Install the MCP Adapter (as a plugin or Composer dependency):
```bash
composer require wordpress/abilities-api wordpress/mcp-adapter
```

That's it. Every ability with `'mcp' => ['public' => true]` is now available to AI agents.

### Connecting Claude Desktop to a Local WordPress Site

Add this to Claude Desktop's config file:

```json
{
  "mcpServers": {
    "my-wordpress": {
      "command": "wp",
      "args": [
        "--path=/path/to/wordpress",
        "mcp-adapter",
        "serve",
        "--server=mcp-adapter-default-server",
        "--user=admin"
      ]
    }
  }
}
```

Claude Desktop now sees your WordPress site as a collection of tools.

### Connecting to a Remote/Live Site

```json
{
  "mcpServers": {
    "my-live-site": {
      "command": "npx",
      "args": ["-y", "@automattic/mcp-wordpress-remote@latest"],
      "env": {
        "WP_API_URL": "https://mysite.com/wp-json/mcp/mcp-adapter-default-server",
        "WP_API_USERNAME": "admin",
        "WP_API_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

The password is a WordPress Application Password (Users → Profile → Application Passwords).

### Built-in MCP Tools

The adapter provides three meta-tools out of the box:

| Tool | What it does |
|------|-------------|
| `mcp-adapter-discover-abilities` | Lists every ability on the site |
| `mcp-adapter-get-ability-info` | Gets the schema/description of one ability |
| `mcp-adapter-execute-ability` | Executes an ability with given input |

AI agents use `discover-abilities` first to understand what's available, then call specific abilities.

---

## How All Three Connect

Here's the full picture in one flow:

```
STEP 1: Plugin registers ability
  wp_register_ability( 'shop/get-orders', [...] )

STEP 2: Three things exist automatically
  ├── REST:  POST /wp-json/wp-abilities/v1/shop/get-orders/run
  ├── MCP:   Claude Desktop sees "get-orders" as a tool
  └── AI:    wp_ai_client_prompt()->using_abilities('shop/get-orders')

STEP 3: Any of these can trigger it
  ├── A JavaScript fetch() call from the admin dashboard
  ├── Claude Desktop calling it as an MCP tool
  ├── Another plugin using it in an AI prompt
  └── A WP-CLI command via the MCP STDIO transport
```

One registration. Multiple consumers. Zero duplication.

---

## What This Means for WordPress

### Sites become programmable by AI

Right now, WordPress sites are passive. You go to the site, you click buttons, you fill forms. The site does what *you* tell it through the UI.

With this stack, WordPress sites gain a **machine-readable interface**. AI agents can connect, understand what the site can do, and operate it - no UI required.

### Plugin interoperability that never existed

Today, WooCommerce doesn't know your email plugin exists. Your SEO plugin doesn't know about your analytics plugin. They're all isolated.

With Abilities:
- WooCommerce registers `woo/get-orders` and `woo/get-products`
- An email plugin registers `email/send-campaign`
- A reporting plugin registers `reports/generate-pdf`
- Neither plugin knows about the others

But an AI agent can see all of them, chain them together, and execute workflows that span multiple plugins - workflows that no single plugin was designed to handle.

*"Get last month's top-selling products, generate a promotional email for each, and schedule them to send next Tuesday."*

Three plugins, zero integration code, orchestrated by AI.

### The App Store moment

Think about what happened when Apple created the App Store:
- Before: Every app had its own download page, payment system, and update mechanism
- After: Shared infrastructure. Common discovery. Unified updates.

WordPress is doing the same for AI:
- **One credential system** (provider plugins)
- **One API** (`wp_ai_client_prompt`)
- **One registry** (Abilities API)
- **One bridge to AI agents** (MCP Adapter)

---

## The Timeline

| What | When |
|------|------|
| WP AI Client (Composer package) | Available now (deprecated for 7.0+) |
| Provider plugins (Anthropic, Google, OpenAI) | Available on WordPress.org now |
| WordPress 7.0 Beta 1 | February 2026 |
| **WordPress 7.0 Official Release** | **April 9, 2026** |
| Abilities API repo | Merged into core (Feb 2026) |
| MCP Adapter | Active - install as plugin |

---

## The One-Paragraph Summary

WordPress 7.0 ships a built-in AI client (`wp_ai_client_prompt()`) so any plugin can make AI calls through a shared, provider-agnostic API - no more per-plugin key management. The Abilities API lets plugins publicly register what they can do, auto-generating REST endpoints and MCP tools with zero extra code. The MCP Adapter connects it all to external AI agents like Claude Desktop, making your WordPress site a collection of tools that AI can discover and operate. Together, these three building blocks transform WordPress from a CMS you operate through a browser into a platform that AI agents can program.

---

## Resources

- [AI Building Blocks Announcement](https://make.wordpress.org/ai/2025/07/17/ai-building-blocks/)
- [WP AI Client GitHub](https://github.com/WordPress/wp-ai-client)
- [Abilities API GitHub](https://github.com/WordPress/abilities-api)
- [MCP Adapter GitHub](https://github.com/WordPress/mcp-adapter)
- [AI Provider for Anthropic](https://wordpress.org/plugins/ai-provider-for-anthropic/)
- [WP 7.0 Merge Proposal](https://make.wordpress.org/core/2026/02/03/proposal-for-merging-wp-ai-client-into-wordpress-7-0/)
- [Practical Guide by Rich Tabor](https://richtabor.com/wordpress-ai-client)
- [AI Providers Explained](https://rich.blog/wordpress-ai-providers/)
- [Make WordPress AI Hub](https://make.wordpress.org/ai/)
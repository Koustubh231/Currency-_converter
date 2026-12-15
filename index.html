import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;

import java.io.IOException;
import java.io.OutputStream;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.URLDecoder;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * Currency Converter - web app + command line, one file, no libraries.
 *
 *   Web:  java CurrencyConverter.java            -> http://localhost:8080
 *   Port: java CurrencyConverter.java 9000
 *   CLI:  java CurrencyConverter.java cli 100 USD INR
 *
 * Requires Java 17+. Rates are fetched live from the free Frankfurter API
 * (European Central Bank data). If the network is unavailable, built-in
 * sample rates are used instead.
 */
public class CurrencyConverter {

    /** Units of each currency per 1 USD. */
    static final Map<String, Double> RATES = new ConcurrentSkipListMap<>();
    static volatile String source = "Built-in sample rates (approximate, offline)";
    static volatile String updated = "n/a";

    static final Map<String, Double> FALLBACK = Map.ofEntries(
            Map.entry("USD", 1.0), Map.entry("EUR", 0.92), Map.entry("GBP", 0.79),
            Map.entry("INR", 83.5), Map.entry("JPY", 150.0), Map.entry("AUD", 1.52),
            Map.entry("CAD", 1.36), Map.entry("CHF", 0.88), Map.entry("CNY", 7.2),
            Map.entry("SGD", 1.34), Map.entry("AED", 3.67));

    static final String RATES_URL = "https://api.frankfurter.dev/v1/latest?base=USD";

    // ---------- rates ----------

    static void loadRates() {
        if (RATES.isEmpty()) RATES.putAll(FALLBACK);
        try {
            HttpClient client = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(5)).build();
            HttpRequest req = HttpRequest.newBuilder(URI.create(RATES_URL)).timeout(Duration.ofSeconds(8)).build();
            String body = client.send(req, HttpResponse.BodyHandlers.ofString()).body();

            int at = body.indexOf("\"rates\"");
            if (at < 0) throw new IOException("Unexpected response");
            Map<String, Double> live = new HashMap<>();
            Matcher m = Pattern.compile("\"([A-Z]{3})\"\\s*:\\s*([0-9.]+)").matcher(body.substring(at));
            while (m.find()) live.put(m.group(1), Double.parseDouble(m.group(2)));
            if (live.size() < 10) throw new IOException("Too few rates");
            live.put("USD", 1.0);

            Matcher d = Pattern.compile("\"date\"\\s*:\\s*\"([^\"]+)\"").matcher(body);
            RATES.clear();
            RATES.putAll(live);
            source = "Live rates from Frankfurter (European Central Bank)";
            updated = d.find() ? d.group(1) : "today";
        } catch (Exception e) {
            System.err.println("Could not fetch live rates (" + e.getMessage() + "); using current rates.");
        }
    }

    static BigDecimal convert(BigDecimal amount, String from, String to) {
        Double f = RATES.get(from), t = RATES.get(to);
        if (f == null || t == null) throw new IllegalArgumentException("Unknown currency");
        return amount.multiply(BigDecimal.valueOf(t / f)).setScale(2, RoundingMode.HALF_UP);
    }

    static BigDecimal rate(String from, String to) {
        return BigDecimal.valueOf(RATES.get(to) / RATES.get(from)).setScale(6, RoundingMode.HALF_UP);
    }

    // ---------- main ----------

    public static void main(String[] args) throws IOException {
        loadRates();

        if (args.length > 0 && args[0].equalsIgnoreCase("cli")) {
            if (args.length != 4) {
                System.out.println("Usage: java CurrencyConverter.java cli <amount> <FROM> <TO>");
                return;
            }
            try {
                String from = args[2].toUpperCase(), to = args[3].toUpperCase();
                BigDecimal amount = new BigDecimal(args[1]);
                System.out.printf("%s %s = %s %s%n", amount.toPlainString(), from, convert(amount, from, to), to);
                System.out.println("(" + source + ", " + updated + ")");
            } catch (Exception e) {
                System.out.println("Error: " + e.getMessage());
            }
            return;
        }

        ScheduledExecutorService refresher = Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r);
            t.setDaemon(true);
            return t;
        });
        refresher.scheduleAtFixedRate(CurrencyConverter::loadRates, 1, 1, TimeUnit.HOURS);

        int port = args.length > 0 ? Integer.parseInt(args[0]) : 8080;
        HttpServer server = HttpServer.create(new InetSocketAddress(port), 0);

        server.createContext("/", ex -> {
            if (!ex.getRequestURI().getPath().equals("/")) {
                send(ex, 404, "text/plain", "Not found");
            } else {
                send(ex, 200, "text/html; charset=utf-8", PAGE);
            }
        });

        server.createContext("/api/rates", ex -> {
            String list = RATES.keySet().stream().map(c -> "\"" + c + "\"")
                    .collect(Collectors.joining(",", "[", "]"));
            send(ex, 200, "application/json",
                    "{\"source\":\"" + source + "\",\"updated\":\"" + updated + "\",\"currencies\":" + list + "}");
        });

        server.createContext("/api/convert", ex -> {
            try {
                Map<String, String> q = query(ex);
                String from = q.getOrDefault("from", "").toUpperCase();
                String to = q.getOrDefault("to", "").toUpperCase();
                BigDecimal amount = new BigDecimal(q.getOrDefault("amount", ""));
                if (amount.signum() < 0) throw new IllegalArgumentException("Amount must not be negative");
                BigDecimal result = convert(amount, from, to);
                send(ex, 200, "application/json",
                        "{\"from\":\"" + from + "\",\"to\":\"" + to + "\",\"amount\":" + amount.toPlainString()
                                + ",\"result\":" + result.toPlainString() + ",\"rate\":" + rate(from, to).toPlainString() + "}");
            } catch (NumberFormatException e) {
                send(ex, 400, "application/json", "{\"error\":\"Enter a valid amount\"}");
            } catch (IllegalArgumentException e) {
                send(ex, 400, "application/json", "{\"error\":\"" + e.getMessage() + "\"}");
            }
        });

        server.start();
        System.out.println("Currency Converter running at http://localhost:" + port);
        System.out.println("Rates: " + source);
    }

    // ---------- helpers ----------

    static Map<String, String> query(HttpExchange ex) {
        Map<String, String> map = new HashMap<>();
        String raw = ex.getRequestURI().getRawQuery();
        if (raw == null) return map;
        for (String pair : raw.split("&")) {
            String[] kv = pair.split("=", 2);
            map.put(URLDecoder.decode(kv[0], StandardCharsets.UTF_8),
                    kv.length > 1 ? URLDecoder.decode(kv[1], StandardCharsets.UTF_8) : "");
        }
        return map;
    }

    static void send(HttpExchange ex, int status, String type, String body) {
        try {
            byte[] bytes = body.getBytes(StandardCharsets.UTF_8);
            ex.getResponseHeaders().set("Content-Type", type);
            ex.sendResponseHeaders(status, bytes.length);
            try (OutputStream os = ex.getResponseBody()) {
                os.write(bytes);
            }
        } catch (IOException ignored) {
        }
    }

    // ---------- front end ----------

    static final String PAGE = """
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Currency Converter</title>
<style>
  :root { --bg:#f5f6fa; --card:#fff; --text:#1c1e26; --muted:#6b7280; --line:#e3e5ec; --accent:#4f46e5; }
  @media (prefers-color-scheme: dark) {
    :root { --bg:#14151a; --card:#1e2028; --text:#eceef4; --muted:#9aa0ae; --line:#2e313c; --accent:#818cf8; }
  }
  * { box-sizing: border-box; }
  body { margin:0; min-height:100vh; display:grid; place-items:center; font-family:system-ui,sans-serif; background:var(--bg); color:var(--text); }
  .card { width:min(440px, 92vw); background:var(--card); border:1px solid var(--line); border-radius:16px; padding:24px; }
  h1 { margin:0 0 18px; font-size:1.4rem; }
  label { display:block; font-size:.8rem; color:var(--muted); margin:0 0 4px; }
  input, select { width:100%; padding:10px 12px; font-size:1rem; border:1px solid var(--line); border-radius:10px; background:var(--card); color:var(--text); }
  .pair { display:grid; grid-template-columns: 1fr auto 1fr; gap:10px; align-items:end; margin-top:14px; }
  button { padding:10px 12px; border:1px solid var(--line); border-radius:10px; background:var(--card); color:var(--text); font-size:1.1rem; cursor:pointer; }
  button:hover { border-color:var(--accent); }
  .out { margin-top:20px; padding:16px; border-radius:12px; background:var(--bg); text-align:center; }
  .big { font-size:1.7rem; font-weight:700; }
  .small { color:var(--muted); font-size:.85rem; margin-top:4px; }
  .foot { margin-top:14px; color:var(--muted); font-size:.75rem; text-align:center; }
</style>
</head>
<body>
<div class="card">
  <h1>Currency Converter</h1>
  <label for="amount">Amount</label>
  <input id="amount" type="number" min="0" step="any" value="100">
  <div class="pair">
    <div><label for="from">From</label><select id="from"></select></div>
    <button id="swap" title="Swap">&#8644;</button>
    <div><label for="to">To</label><select id="to"></select></div>
  </div>
  <div class="out">
    <div class="big" id="result">-</div>
    <div class="small" id="rate"></div>
  </div>
  <div class="foot" id="source"></div>
</div>

<script>
const $ = id => document.getElementById(id);

async function convert() {
  try {
    const q = new URLSearchParams({ amount: $('amount').value, from: $('from').value, to: $('to').value });
    const res = await fetch('/api/convert?' + q);
    const d = await res.json();
    if (!res.ok) throw new Error(d.error);
    $('result').textContent = Number(d.result).toLocaleString(undefined, { minimumFractionDigits: 2 }) + ' ' + d.to;
    $('rate').textContent = '1 ' + d.from + ' = ' + d.rate + ' ' + d.to;
  } catch (e) {
    $('result').textContent = '-';
    $('rate').textContent = e.message;
  }
}

async function init() {
  const info = await (await fetch('/api/rates')).json();
  for (const c of info.currencies) {
    $('from').add(new Option(c, c));
    $('to').add(new Option(c, c));
  }
  $('from').value = 'USD';
  $('to').value = info.currencies.includes('INR') ? 'INR' : info.currencies[1];
  $('source').textContent = info.source + ' (' + info.updated + ')';
  convert();
}

['amount', 'from', 'to'].forEach(id => $(id).addEventListener('input', convert));
$('swap').addEventListener('click', () => {
  const f = $('from').value; $('from').value = $('to').value; $('to').value = f; convert();
});
init();
</script>
</body>
</html>
""";
}

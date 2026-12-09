package com.nannetwork.portal;

import android.annotation.SuppressLint;
import android.content.Context;
import android.content.Intent;
import android.graphics.Bitmap;
import android.net.ConnectivityManager;
import android.net.Network;
import android.net.NetworkCapabilities;
import android.net.Uri;
import android.os.Bundle;
import android.view.View;
import android.webkit.CookieManager;
import android.webkit.DownloadListener;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebResourceError;
import android.webkit.WebResourceRequest;
import android.webkit.WebResourceResponse;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.Button;
import android.widget.LinearLayout;

import androidx.activity.OnBackPressedCallback;
import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;

public class MainActivity extends AppCompatActivity {

    private WebView webView;
    private LinearLayout loadingOverlay;
    private LinearLayout errorOverlay;
    private ValueCallback<Uri[]> fileUploadCallback;
    private boolean hasPageError = false;
    private File offlineCacheDir;
    private String portalAuthority;

    private final ActivityResultLauncher<Intent> fileChooserLauncher =
            registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> {
                if (fileUploadCallback == null) return;
                Uri[] results = WebChromeClient.FileChooserParams.parseResult(result.getResultCode(), result.getData());
                fileUploadCallback.onReceiveValue(results);
                fileUploadCallback = null;
            });

    private boolean isNetworkAvailable() {
        try {
            ConnectivityManager cm = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
            if (cm == null) return false;
            Network nw = cm.getActiveNetwork();
            if (nw == null) return false;
            NetworkCapabilities caps = cm.getNetworkCapabilities(nw);
            return caps != null && (
                    caps.hasTransport(NetworkCapabilities.TRANSPORT_WIFI)
                    || caps.hasTransport(NetworkCapabilities.TRANSPORT_CELLULAR)
                    || caps.hasTransport(NetworkCapabilities.TRANSPORT_ETHERNET));
        } catch (Exception e) {
            return false;
        }
    }

    private void applyOptimalCacheMode() {
        if (webView == null) return;
        WebSettings settings = webView.getSettings();
        if (isNetworkAvailable()) {
            settings.setCacheMode(WebSettings.LOAD_DEFAULT);
        } else {
            settings.setCacheMode(WebSettings.LOAD_CACHE_ELSE_NETWORK);
        }
    }

    private String sha256(String input) {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            byte[] digest = md.digest(input.getBytes(StandardCharsets.UTF_8));
            StringBuilder sb = new StringBuilder();
            for (byte b : digest) {
                sb.append(String.format("%02x", b));
            }
            return sb.toString();
        } catch (Exception e) {
            return Integer.toHexString(input.hashCode());
        }
    }

    private String guessMimeType(String path, String contentTypeHeader) {
        if (contentTypeHeader != null && !contentTypeHeader.trim().isEmpty()) {
            String ct = contentTypeHeader.split(";")[0].trim().toLowerCase();
            if (!ct.isEmpty() && !ct.equals("application/octet-stream")) {
                return ct;
            }
        }
        String p = path.toLowerCase();
        if (p.endsWith(".css")) return "text/css";
        if (p.endsWith(".js")) return "application/javascript";
        if (p.endsWith(".png")) return "image/png";
        if (p.endsWith(".jpg") || p.endsWith(".jpeg")) return "image/jpeg";
        if (p.endsWith(".svg")) return "image/svg+xml";
        if (p.endsWith(".woff2")) return "font/woff2";
        if (p.endsWith(".woff")) return "font/woff";
        if (p.endsWith(".ttf")) return "font/ttf";
        if (p.endsWith(".json")) return "application/json";
        return "text/html";
    }

    private WebResourceResponse readFromOfflineCache(String cacheKey, String path) {
        try {
            if (offlineCacheDir == null) return null;
            File datFile = new File(offlineCacheDir, cacheKey + ".dat");
            File metaFile = new File(offlineCacheDir, cacheKey + ".meta");
            if (!datFile.exists() || datFile.length() == 0) return null;
            String mimeType = guessMimeType(path, null);
            if (metaFile.exists()) {
                try (FileInputStream mis = new FileInputStream(metaFile)) {
                    byte[] mb = new byte[(int) Math.min(metaFile.length(), 256)];
                    int read = mis.read(mb);
                    if (read > 0) {
                        String saved = new String(mb, 0, read, StandardCharsets.UTF_8).trim();
                        if (!saved.isEmpty()) mimeType = saved;
                    }
                }
            }
            String encoding = (mimeType.startsWith("text/") || mimeType.equals("application/javascript") || mimeType.equals("application/json")) ? "UTF-8" : null;
            return new WebResourceResponse(mimeType, encoding, new FileInputStream(datFile));
        } catch (Exception e) {
            return null;
        }
    }

    private void saveToOfflineCache(String cacheKey, String mimeType, byte[] data) {
        if (offlineCacheDir == null || data == null || data.length == 0) return;
        try {
            if (!offlineCacheDir.exists()) offlineCacheDir.mkdirs();
            File tmpDat = new File(offlineCacheDir, cacheKey + ".dat.tmp");
            File datFile = new File(offlineCacheDir, cacheKey + ".dat");
            try (FileOutputStream fos = new FileOutputStream(tmpDat)) {
                fos.write(data);
            }
            tmpDat.renameTo(datFile);

            File tmpMeta = new File(offlineCacheDir, cacheKey + ".meta.tmp");
            File metaFile = new File(offlineCacheDir, cacheKey + ".meta");
            try (FileOutputStream mfos = new FileOutputStream(tmpMeta)) {
                mfos.write(mimeType.getBytes(StandardCharsets.UTF_8));
            }
            tmpMeta.renameTo(metaFile);
        } catch (Exception ignored) {
        }
    }

    private boolean isCacheablePortalPath(Uri uri) {
        if (uri == null || portalAuthority == null) return false;
        String auth = uri.getAuthority();
        if (auth == null || !auth.equalsIgnoreCase(portalAuthority)) return false;
        String path = uri.getPath();
        if (path == null || path.isEmpty() || path.equals("/") || path.equals("/login")) return true;
        return path.startsWith("/static/");
    }

    @SuppressLint("SetJavaScriptEnabled")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        offlineCacheDir = new File(getFilesDir(), "offline_cache");
        try {
            portalAuthority = Uri.parse(BuildConfig.PORTAL_URL).getAuthority();
        } catch (Exception ignored) {
        }

        webView = findViewById(R.id.webView);
        loadingOverlay = findViewById(R.id.loadingOverlay);
        errorOverlay = findViewById(R.id.errorOverlay);
        Button retryButton = findViewById(R.id.retryButton);

        CookieManager cookieManager = CookieManager.getInstance();
        cookieManager.setAcceptCookie(true);
        cookieManager.setAcceptThirdPartyCookies(webView, true);

        WebSettings settings = webView.getSettings();
        settings.setJavaScriptEnabled(true);
        settings.setDomStorageEnabled(true);
        settings.setDatabaseEnabled(true);
        settings.setAllowFileAccess(true);
        settings.setUseWideViewPort(true);
        settings.setLoadWithOverviewMode(true);
        settings.setSupportZoom(false);
        settings.setBuiltInZoomControls(false);
        applyOptimalCacheMode();

        webView.setWebViewClient(new WebViewClient() {
            @Override
            public WebResourceResponse shouldInterceptRequest(WebView view, WebResourceRequest request) {
                if (request == null || request.getUrl() == null) return null;
                if (!"GET".equalsIgnoreCase(request.getMethod())) return null;
                Uri uri = request.getUrl();
                if (!isCacheablePortalPath(uri)) return null;

                String path = uri.getPath() != null ? uri.getPath() : "/";
                String query = uri.getQuery();
                String keySource = path + (query != null && !query.isEmpty() ? "?" + query : "");
                String cacheKey = sha256(keySource);

                if (isNetworkAvailable()) {
                    HttpURLConnection conn = null;
                    try {
                        URL url = new URL(uri.toString());
                        conn = (HttpURLConnection) url.openConnection();
                        conn.setRequestMethod("GET");
                        conn.setConnectTimeout(4000);
                        conn.setReadTimeout(8000);
                        conn.setInstanceFollowRedirects(true);
                        int code = conn.getResponseCode();
                        if (code == 200) {
                            String mimeType = guessMimeType(path, conn.getContentType());
                            ByteArrayOutputStream baos = new ByteArrayOutputStream();
                            byte[] buf = new byte[8192];
                            try (InputStream is = conn.getInputStream()) {
                                int n;
                                while ((n = is.read(buf)) != -1) {
                                    baos.write(buf, 0, n);
                                }
                            }
                            byte[] bytes = baos.toByteArray();
                            if (bytes.length > 0) {
                                saveToOfflineCache(cacheKey, mimeType, bytes);
                                String encoding = (mimeType.startsWith("text/") || mimeType.equals("application/javascript") || mimeType.equals("application/json")) ? "UTF-8" : null;
                                return new WebResourceResponse(mimeType, encoding, new ByteArrayInputStream(bytes));
                            }
                        }
                    } catch (Exception ignored) {
                    } finally {
                        if (conn != null) conn.disconnect();
                    }
                }

                // Offline or server unreachable -> serve from local disk mirror
                return readFromOfflineCache(cacheKey, path);
            }

            @Override
            public void onPageStarted(WebView view, String url, Bitmap favicon) {
                hasPageError = false;
                errorOverlay.setVisibility(View.GONE);
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                CookieManager.getInstance().flush();
                if (!hasPageError) {
                    loadingOverlay.setVisibility(View.GONE);
                    errorOverlay.setVisibility(View.GONE);
                }
            }

            @Override
            public void onReceivedError(WebView view, WebResourceRequest request, WebResourceError error) {
                if (request != null && request.isForMainFrame()) {
                    hasPageError = true;
                    loadingOverlay.setVisibility(View.GONE);
                    errorOverlay.setVisibility(View.VISIBLE);
                }
            }

            @Override
            public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
                if (request == null || request.getUrl() == null) return false;
                Uri uri = request.getUrl();
                String scheme = uri.getScheme() != null ? uri.getScheme().toLowerCase() : "";
                String host = uri.getHost() != null ? uri.getHost().toLowerCase() : "";

                if (scheme.equals("tel") || scheme.equals("mailto") || scheme.equals("whatsapp")
                        || host.contains("wa.me") || host.contains("whatsapp.com")) {
                    try {
                        startActivity(new Intent(Intent.ACTION_VIEW, uri));
                    } catch (Exception ignored) {
                    }
                    return true;
                }
                return false;
            }
        });

        webView.setWebChromeClient(new WebChromeClient() {
            @Override
            public boolean onShowFileChooser(WebView view, ValueCallback<Uri[]> filePathCallback, FileChooserParams fileChooserParams) {
                if (fileUploadCallback != null) {
                    fileUploadCallback.onReceiveValue(null);
                }
                fileUploadCallback = filePathCallback;
                try {
                    Intent intent = fileChooserParams.createIntent();
                    fileChooserLauncher.launch(intent);
                } catch (Exception e) {
                    fileUploadCallback = null;
                    return false;
                }
                return true;
            }
        });

        webView.setDownloadListener(new DownloadListener() {
            @Override
            public void onDownloadStart(String url, String userAgent, String contentDisposition, String mimetype, long contentLength) {
                try {
                    startActivity(new Intent(Intent.ACTION_VIEW, Uri.parse(url)));
                } catch (Exception ignored) {
                }
            }
        });

        retryButton.setOnClickListener(v -> {
            errorOverlay.setVisibility(View.GONE);
            loadingOverlay.setVisibility(View.VISIBLE);
            applyOptimalCacheMode();
            webView.loadUrl(BuildConfig.PORTAL_URL);
        });

        getOnBackPressedDispatcher().addCallback(this, new OnBackPressedCallback(true) {
            @Override
            public void handleOnBackPressed() {
                if (webView.canGoBack()) {
                    webView.goBack();
                } else {
                    finish();
                }
            }
        });

        if (savedInstanceState != null) {
            webView.restoreState(savedInstanceState);
        } else {
            webView.loadUrl(BuildConfig.PORTAL_URL);
        }
    }

    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        webView.saveState(outState);
    }

    @Override
    protected void onPause() {
        super.onPause();
        CookieManager.getInstance().flush();
    }
}

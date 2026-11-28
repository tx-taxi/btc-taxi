# Footer assets only. The root Dockerfile remains the normal full build.
FROM pokbpovco5phjc8qbdg13erj:fd3a47b957f4da7ae2fd19117aac250a27d95de3
USER root
COPY frontend/src/resources/urouter-footer.js /usr/share/nginx/html/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /usr/share/nginx/html/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /usr/share/nginx/html btc d8c9b510f63b27b7 && rm /tmp/patch-urouter-footer.cjs
USER root

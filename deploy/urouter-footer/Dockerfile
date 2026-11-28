# Footer assets only. The root Dockerfile remains the normal full build.
FROM pokbpovco5phjc8qbdg13erj:a0c8265353eaacacdf17586db67c8b23469da850
USER root
COPY frontend/src/resources/urouter-footer.js /usr/share/nginx/html/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /usr/share/nginx/html/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /usr/share/nginx/html btc 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER root

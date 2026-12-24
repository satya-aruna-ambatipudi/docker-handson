ARG version
FROM almalinux:${version:-9}
ARG course=Docker\
    trainer=SivaKumar\
    duration=10hrs
ENV course=${course}\
    trainer=${trainer}\
    duration=${duration}
RUN echo "course is ${course}, trainer is ${trainer}"
CMD ["sleep","200"]
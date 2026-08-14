FROM python:3.15.0rc1-trixie
RUN pip install flask==3.1.3

COPY code/ /var/opt/

WORKDIR /var/opt
CMD python app.py

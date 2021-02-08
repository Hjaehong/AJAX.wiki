create table linereply(
    bunho number(4),
    line_reply varchar2(1000),
    primary key(bunho)
);

create sequence linreply_bunho_seq;
### Protseduurid ja vaated

CREATE PROCEDURE get_personal_ads(IN fname VARCHAR(150), IN email VARCHAR(150)) 
SELECT person.full_name, person.phone_nr, person.e_mail, kuulutus.category, kuulutus.description, kuulutus.begin,
kuulutus.end, kuulutus.location from person INNER JOIN kuulutus ON person.person_id=kuulutus.person_id 
where email=e_mail and fname=full_name 

CREATE PROCEDURE add_person(IN full_name VARCHAR(150), IN phone_nr INT(11), IN e_mail VARCHAR(150)) 
INSERT INTO person(full_name, phone_nr, e_mail) VALUES (full_name,phone_nr,e_mail)


CREATE PROCEDURE add_ad(IN category VARCHAR(150), IN description VARCHAR(1000), IN begin DATE, IN end DATE, IN location VARCHAR(150)) 
INSERT INTO kuulutus(category, description, begin, end, location) VALUES (category,description,begin,end,location)



CREATE VIEW v_all_data(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name, 
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin, 
		kuulutus.end,kuulutus.location from person 
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id


CREATE VIEW v_statistics(category, count)
AS
SELECT category , count(category)as count 
		from kuulutus group by category



CREATE VIEW v_it_teenused(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name,
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin,
		kuulutus.end, kuulutus.location from person
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id
        WHERE kuulutus.category='IT-teenused'



CREATE VIEW v_iluteenused(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name,
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin,
		kuulutus.end, kuulutus.location from person
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id
        WHERE kuulutus.category='Iluteenused'



CREATE VIEW v_finantsteenused(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name,
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin,
		kuulutus.end, kuulutus.location from person
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id
        WHERE kuulutus.category='Finantsteenused'



CREATE VIEW v_varia(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name,
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin,
		kuulutus.end, kuulutus.location from person
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id
        WHERE kuulutus.category='Varia'



CREATE VIEW v_puhastusteenused(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name,
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin,
		kuulutus.end, kuulutus.location from person
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id
        WHERE kuulutus.category='Puhastusteenused'



CREATE VIEW v_opetamine(full_name, phone_nr, e_mail, category, description, begin, end, location)
AS
SELECT  person.full_name,
		person.phone_nr, person.e_mail, 
		kuulutus.category, kuulutus.description, kuulutus.begin,
		kuulutus.end, kuulutus.location from person
		INNER JOIN kuulutus ON
		person.person_id=kuulutus.person_id
        WHERE kuulutus.category='Õpetamine'

CREATE VIEW v_city(location, count)
AS
SELECT location , count(location)as count 
from kuulutus group by location


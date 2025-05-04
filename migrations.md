<?php

declare(strict_types=1);

namespace Migrations;

use Doctrine\DBAL\Schema\Schema;
use Doctrine\Migrations\AbstractMigration;

/**
 * Auto-generated Migration: Please modify to your needs!
 */
final class Version20250504151938 extends AbstractMigration
{
    public function getDescription(): string
    {
        return 'generate user table';
    }

    public function up(Schema $schema): void
    {
        $table = $schema->createTable('user');
        $table->addColumn('id', 'integer', ['unsigned' => true, 'autoincrement' => true]);
        $table->addColumn('login', 'string', ['notnull' => true, 'length' => 200]);
        $table->addColumn('password', 'string', ['notnull' => true, 'length' => 200]);
        $table->addColumn('email', 'string', ['notnull' => true]);
        $table->addColumn('status', 'integer', ['notnull' => true, 'default' => 1]);
        $table->addColumn('date_created', 'datetime', ['notnull' => true]);
        $table->setPrimaryKey(['id']);
        $table->addOption('engine', 'InnoDB');

        $table = $schema->getTable('user');
        $table->addIndex(['login'], 'user_login_index');
        $table->addIndex(['date_created'], 'user_datecreation_index');
    }

    public function down(Schema $schema): void
    {
        $schema->dropTable('user');
    }
}

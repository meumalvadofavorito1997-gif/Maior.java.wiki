Welcome to the Maior.java wiki
// server.js
const express = require('express');
const sqlite3 = require('sqlite3').verbose();
const path = require('path');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
const cors = require('cors');

const app = express();
app.use(cors());
app.use(express.json());
app.use(express.static('public'));

const DB_PATH = path.join(__dirname, 'diet.db');
const db = new sqlite3.Database(DB_PATH, err => {
  if (err) console.error('DB error', err);
  else console.log('SQLite conectado em', DB_PATH);
});

const JWT_SECRET = process.env.JWT_SECRET || 'muda_esta_chave_em_producao';

// Cria tabelas
db.serialize(() => {
  db.run(`CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUT
